# Graphics Performance Inspection and Improvement Guide

Reviewed by: Claude Sonnet 5.5
Date: 2026-11-08

## Objective

Inspect and improve the rendering performance of the `grok_4_7` Python application in `python3.13/src/grok_4_7/`. It shows two trame pages:

| Page id | Top section | Bottom section | Moving content |
| --- | --- | --- | --- |
| `coord_2d` | coordinate system (one scalable square) | bouncing squares | up to 40 squares (default max 20) |
| `cubes_3d` | single rotating 3D cube | exploding cubes | up to 100 cubes (default max 10) in a wireframe sphere |

Each section owns its own `pv.Plotter`, so a page renders two plotters at once.

The application uses (see `python3.13/pyproject.toml`):

- Python `>=3.13,<3.14`
- `pyvista` (VTK wrapper; `pv.Plotter(off_screen=True)`)
- `trame` (server, state, controller, `SinglePageLayout` from `trame.ui.vuetify3`)
- `trame-vtk` (VTK views and image transport)
- `trame-vuetify` (Vuetify 3 widgets for toolbar, sliders, dividers)
- `trame-pyvista` (`plotter_ui` embeds each plotter in the page)
- `numpy` (installed as a PyVista dependency; used to build mesh points)
- Dev tooling: `pytest`, `pytest-cov`, `pytest-mock`, `mypy`, `ruff`

The target is smooth animation and stable FPS while moving 2D squares and 3D cubes, without breaking the architecture rules below.

---

## Important Architecture Notes

PyVista is a Python interface around VTK. Trame provides the browser UI and the transport between the Python/VTK server and the browser.

### How this project renders

The app is **server-rendered**:

- `app._plotter()` creates `pv.Plotter(off_screen=True)`. VTK renders on the Python server.
- `app._view()` calls `plotter_ui(plotter, mode="server", add_menu=False, default_server_rendering=True, server=server)`. The browser receives rendered images and sends mouse events back.
- `PageHost._track_view()` collects each view's `update` callable. `PageHost.refresh_views()` calls them to push the newest frame.

Consequences:

- Browser hardware acceleration does **not** speed up the 3D/2D scene itself. Frame cost is VTK render time on the server plus image encoding and transport.
- Server CPU/GPU (the machine running `python -m grok_4_7`), image size, and network (when remote) decide FPS. Browser GPU only helps with page compositing and image display.
- Camera orbit and zoom are VTK interactor events (`RightDragOrbitStyle` in `adapters/orbit_style.py`) handled on the server. Every orbit event triggers a server render. They are not client-side navigation.
- A client-side (`mode="client"`/VTK.js) view would move rendering to the browser GPU, but it needs mesh/state sync and changes the adapter layer. Treat it as an option for large scenes only after measuring (see "Rendering Modes by Object Count").

Browser hardware acceleration also does **not** solve slow Python loops, repeated VTK object construction, repeated mesh uploads, excessive server-to-browser synchronization, or full scene rebuilds.

### Architecture rules to keep

Dependencies point inward: `math`/`geometry` → `simulation`/`scene` → `adapters` → `app`. Any performance change must respect this:

- Pure math and simulation modules (`features/*/math.py`, `simulation.py`, `effects.py`, `orbit.py`, `picking.py`, `frame_time.py`) do not import PyVista, VTK, or trame. Keep them NumPy/stdlib only.
- Scenes (`features/*/scene.py`) talk to the `SceneRenderer`, `CameraController`, `ViewPicker`, and `LifecyclePort` protocols in `ports.py`. Do not import `pyvista` in a scene. Add a method to the port plus the adapter instead.
- Only `adapters/pyvista_renderer.py` (`PyVistaRenderer`, `PyVistaCamera`), `adapters/pyvista_picker.py`, and `adapters/orbit_style.py` touch the plotter/VTK. Optimizations of actors, render calls, and render quality belong here.
- Concretes are built only in `app.build_app()` / `app.main()`. No module-level plotters and no `server.start()` at import time.
- Inject `clock` and `rng`. Do not read `time` or `random` globals in domain code. Measurement code must use an injected clock, not module `global` counters.
- Logging uses `logging`, never `print`. Production modules use snake_case, `Final` constants, frozen slotted dataclasses, and functions ≤ 20 lines.
- Tests live in `python3.13/tests/` (fakes in `tests/fakes/renderers.py`). The default `pytest` run needs branch coverage ≥ 90% and excludes tests marked `integration`.

---

## Project Map (where each performance concern lives)

| Concern | Location |
| --- | --- |
| Composition root, plotter/view/timer factories, state handlers | `src/grok_4_7/app.py` |
| Page lifecycle: build, tick, dispose, close plotters | `src/grok_4_7/pages/host.py` (`PageHost`) |
| Vuetify layout, view box (`height: 420px`), sliders | `src/grok_4_7/pages/mount.py` |
| 60 Hz async timer (`FRAME_SECONDS = 1/60`) | `src/grok_4_7/adapters/frame_timer.py` (`AsyncFrameTimer`) |
| Frame-delta clamp (`MAX_DELTA_SECONDS = 0.25`) | `src/grok_4_7/frame_time.py` |
| Per-page tick fan-out | `src/grok_4_7/lifecycle.py` (`TickRegistry`) |
| Actor add/remove/transform/color, `render()` | `src/grok_4_7/adapters/pyvista_renderer.py` |
| Camera, parallel projection, zoom limits | `PyVistaCamera` in the same file |
| Mouse picking and right-drag orbit | `adapters/pyvista_picker.py`, `adapters/orbit_style.py` |
| Grid, axes, labels, square mesh | `features/coordinate_system/geometry.py` |
| Square physics (`MAX_SUBSTEP_SECONDS = 0.02`) | `features/bouncing_squares/{math,simulation,scene}.py` |
| Cube mesh, rotation per second | `features/cube_3d/{geometry,scene}.py` |
| Cube physics, sphere (32×32 wireframe), bursts | `features/cubes_exploding/{math,simulation,effects,geometry,scene}.py` |

### What the code already does well (keep it)

- Meshes are built once. `BouncingSquaresScene` and `ExplodingScene` keep one shared mesh (`build_square()`, `build_unit_cube()`) and add one named actor per object.
- Moving objects use `PyVistaRenderer.set_transform()` (actor position, orientation, scale). Geometry is never rebuilt per frame.
- Static scene content (grid, axes, labels, boundary sphere, axis lines) is added once in each scene's `build()`.
- Motion is time-based (`speed * delta_seconds`), with a clamped delta and sub-stepping for fast squares.
- One async timer per page. `PageHost.leave()` stops the timer, disposes scenes, closes plotters, and clears the layout.
- Low-complexity geometry: 4-point quad, `pv.Cube()`, one sphere with 32 segments.

### Known hotspots to inspect first

1. **Duplicate renders per tick.** `PageHost._on_tick()` fires the registry, then `refresh_views()`. Each scene's `step()` also calls `renderer.refresh()` (`plotter.render()`), and `PageHost.on_frame` (`_sync_status`) calls `state.flush()` every tick. One logical frame can render up to once per scene and then push the image once per view. Target: one render and one image push per plotter per tick.
2. **Target frame rate.** `FRAME_SECONDS` is `1/60`. With two server-rendered plotters per page, start at 30 FPS and raise it only after the measurements below show headroom.
3. **Redundant state flush.** `_sync_status()` assigns status strings and calls `state.flush()` every tick even when nothing changed. Push only on change.
4. **Per-object Python loops.** `BouncingSimulation.step()` builds new `SquareState` objects each substep and checks all pairs (`removal_order`, O(n²), n ≤ 40). `step_simulation` for cubes is the same (n ≤ 100). Profile before vectorizing.
5. **One `set_transform` per actor per frame**, each setting position, orientation, and scale on a VTK actor. Measure it for the maximum cube/square count.
6. **Render quality settings are never tuned.** There is no interactive vs. still quality, no anti-aliasing control, and no image-quality or update-rate setting on `plotter_ui`. Check what `trame-pyvista` exposes for your installed version before adding anything.
7. **Burst effects are data only.** `BurstBook` tracks bursts but does not create actors. If drawing bursts is added, use pooled/reused actors, not a new plotter object per explosion.
8. **No performance instrumentation exists.** There is no FPS counter or timing in the repository yet.

---

## First: Inspect Before Refactoring

Add performance measurements before changing the drawing implementation.

Measure:

- Actual frames per second **per plotter**, and the timer tick rate (`AsyncFrameTimer` target is 60 Hz).
- Time in `PageHost._on_tick()` split into: `TickRegistry.fire()` (simulation + `set_transform`), `_sync_status()` (including `state.flush()`), and `refresh_views()` (image push).
- Time in `PyVistaRenderer.refresh()` (`plotter.render()`).
- Time in `step_simulation()` / `BouncingSimulation.step()` for the maximum counts (100 cubes, 40 squares).
- Number of actors per plotter (`len(plotter.actors)`), and total points/cells.
- Number of `render()` calls and `view.update()` calls per second per plotter. They should match the tick rate, not exceed it.
- Python process CPU utilization (the server does the rendering).
- Browser CPU/GPU usage using browser developer tools (image decode and compositing).
- Network/WebSocket traffic and image size if the trame app is remote.

Use `time.perf_counter()` for high-resolution timing. The project already injects it: `app._timer()` passes `settings.clock or time.perf_counter` to `AsyncFrameTimer`.

### Where to put the measurement

Add a small, injectable `FrameStats` class (new module, e.g. `src/grok_4_7/frame_stats.py`, no PyVista import) that takes the same `clock` callable. Call it from `PageHost._on_tick()` (one place per page) and log with `logging` at `INFO`/`DEBUG`. Do not use `print` and do not use module-level `global` counters; both break the project's rules and make tests nondeterministic. Test it with a fake clock in `python3.13/tests/grok_4_7/`.

Example FPS measurement:

```python
from collections.abc import Callable
import logging

logger = logging.getLogger(__name__)


class FrameStats:
    """Counts ticks and logs frames per second once per reporting window."""

    def __init__(self, clock: Callable[[], float], window_seconds: float = 1.0) -> None:
        self._clock = clock
        self._window_seconds = window_seconds
        self._window_start = clock()
        self._frames = 0

    def record_frame(self) -> None:
        self._frames += 1
        now = self._clock()
        elapsed = now - self._window_start
        if elapsed >= self._window_seconds:
            logger.info("FPS: %.1f", self._frames / elapsed)
            self._frames = 0
            self._window_start = now
```

For one-off profiling, run the app under `cProfile` (`python -m cProfile -o grok.prof -m grok_4_7`) and inspect the result with `pstats`, instead of adding permanent timing code.

---

# Highest-Priority Improvements

## 1. Never recreate cubes, meshes, actors, plotters, or views every frame

Status in this project: **already satisfied** for squares and cubes. Keep it that way. Per-frame code (`BouncingSquaresScene.step`, `ExplodingScene.step`, `CubeScene.step`) only calls `renderer.set_transform()` and `renderer.remove()`. `build_square()`, `build_unit_cube()`, `build_grid()` and the sphere are built once.

Avoid code patterns such as:

```python
def update_frame():
    plotter.clear()
    plotter.add_mesh(pv.Cube(center=new_position))
    plotter.render()
```

Also avoid (including inside a scene's `step()`):

```python
def update_frame():
    cube = pv.Cube(center=new_position)
    plotter.add_mesh(cube)
```

Creating a new mesh and actor every frame is expensive. It can also leave old actors in the scene, causing progressively lower FPS and higher memory usage. Also remember `PageHost` builds two new plotters on every page switch, so do not wire per-frame code to page-level state.

Instead:

- Create the geometry once.
- Add it to the scene once, through `SceneRenderer.add_mesh(mesh, MeshDisplay(name, ...))`.
- Reference the actor by its **name**. `PyVistaRenderer` keeps no actor handle; it looks it up in `plotter.actors[name]`. Names are the object registry (`square-<n>`, `exploding-cube-<n>`, `cube`, `grid`, ...).
- Update that actor's transform with `SceneRenderer.set_transform(name, Transform(...))`.
- Render only after the state update.

Preferred approach in this codebase:

```python
renderer.add_mesh(unit_cube, MeshDisplay(cube.name, cube.color))  # once, on spawn
renderer.set_transform(cube.name, Transform(position, orientation_radians, edge_length))  # each frame
renderer.refresh()  # once per tick, see item 3
```

Underlying PyVista adapter code (`pyvista_renderer.py`):

```python
actor.position = (x, y, z)
actor.orientation = degrees_xyz
actor.scale = (s, s, s)
```

When using raw VTK actors, transform updates are usually much cheaper than replacing polygonal geometry.

## 2. Use actor transforms for moving rigid squares/cubes

Status: **already satisfied** through `Transform` (position, radian orientation, uniform scale) and `PyVistaRenderer.set_transform()`. Squares rotate around Z only; cubes rotate on all axes.

When a square or cube only translates, rotates, or scales, do not regenerate vertex data. The VTK actor offers:

- `SetPosition(x, y, z)` / `actor.position` for translation.
- `SetOrientation(x_angle, y_angle, z_angle)` / `actor.orientation` for rotation (**degrees**; the adapter converts from radians).
- `SetScale(x_scale, y_scale, z_scale)` / `actor.scale` for scaling.
- `SetUserTransform(...)` or `SetUserMatrix(...)` for advanced transformations.

This retains one geometry object and only changes the actor transform.

Possible refinement: `set_transform` writes three actor properties per call. If measurements show it is significant for 100 cubes, skip writes for unchanged values (for example scale, which is constant per cube) or set a single `SetUserMatrix` built with NumPy. Add that only inside `PyVistaRenderer`, never in a scene.

For moving squares in the 2D coordinate plane, each square is a flat 4-point quad (`build_square()`) at `z = 0`, moved in the XY plane. Keep it that way.

## 3. Render at a controlled frame rate

Do not call rendering from every input, timer, physics calculation, callback, slider update, or loop iteration.

Status in this project: **partially satisfied**. The page has one async timer (`AsyncFrameTimer`, non-blocking: `await sleep(1/60)`), time-based motion, and a clamped delta. But one tick can render more than once (see "Known hotspots", item 1): each scene's `step()` calls `renderer.refresh()`, and `PageHost._on_tick()` then calls `refresh_views()`.

Recommended change:

- Remove `renderer.refresh()` from the per-frame `step()` of scenes. Let `PageHost._on_tick()` render and push each plotter once per tick.
- Keep `refresh()` after one-off events (build, spawn, slider change) where no tick follows soon.
- Make the tick rate a named constant (`FRAME_SECONDS` in `frame_time.py`) and start with 30 FPS (`1/30`). Increase toward 60 FPS only after `FrameStats` shows the server sustains it with two plotters.
- Skip the render for a tick when nothing changed (empty squares list, cube not created yet, no active bursts).

Set a maximum rendering frequency:

- Start with 30 FPS for server-driven browser rendering.
- Increase toward 60 FPS only after profiling confirms the system can sustain it.
- For non-critical updates, 15–30 FPS can be visually sufficient.

At 60 FPS, one frame has only 1/60 ≈ 16.67 ms. At 30 FPS, one frame has 1/30 ≈ 33.33 ms. Two server-rendered plotters plus image encoding must fit in that budget.

Use an animation loop that schedules one update at a time. Do not use a tight `while True` loop that blocks the trame event loop. `AsyncFrameTimer._loop()` is the accepted pattern: it awaits `sleep`, and `stop()` cancels the task.

Avoid:

```python
while True:
    update_positions()
    plotter.render()
```

Use an event-loop-compatible periodic callback, timer, or trame controller method instead (as `AsyncFrameTimer` does).

## 4. Batch multiple moving squares into one mesh when possible

Status: **not needed yet**. The caps are 40 squares and 100 cubes (see Rendering Modes by Object Count). Use one actor per object. Revisit only if measurements show actor overhead at the cube maximum.

If there are many squares/cubes, a separate actor per object may become expensive.

For a large number of similarly shaped objects:

- Combine static geometry into one `PolyData` or `MultiBlock` object when independent transforms are not needed.
- Use glyphing/instancing where appropriate.
- Use point data such as position, scale, color, and orientation to represent many repeated objects.
- Update only the point positions or transformation-related arrays.

PyVista’s glyph workflows can be effective for repeated geometry.

Conceptual example:

```python
points = pv.PolyData(initial_positions)
points["scale"] = scales

glyphs = points.glyph(
    geom=pv.Cube(),
    scale="scale",
    orient=False,
)

actor = plotter.add_mesh(glyphs)
```

For moving objects, update the existing points rather than clearing and recreating the entire scene.

Important: this project needs per-object color (`random_diffuse_hex`) and per-object removal on collision. Glyphs would need a color array and in-place point removal, and the batched code must live behind `SceneRenderer`/`PyVistaRenderer`. Benchmark this approach against actor transforms. For a small number of cubes, separate actors are simpler and sufficiently fast. For hundreds or thousands, batching or glyphing is usually preferable.

## 5. Do not rebuild static scene elements

The following should be created once and then reused. Status: **satisfied** in each scene's `build()`.

- Coordinate axes (`build_axis_line`) and grid (`build_grid`).
- Axis labels (`axis_label_anchors` via `add_label`).
- Background (`set_background`).
- Camera (`PyVistaCamera.show_orthographic` / `show_orbit`).
- Boundary sphere (scaled with `set_transform`, not rebuilt, when the slider changes).
- Static square/cube geometry.
- UI layout and trame view objects (rebuilt only when the page changes).

Do not repeatedly call methods that add axes, grids, text labels, or meshes during animation.

Avoid patterns such as the following inside the per-frame update function:

```python
plotter.clear()
plotter.add_axes()
plotter.show_grid()
plotter.add_mesh(...)
```

Note: `BouncingSquaresScene` currently rebuilds the grid itself in `_add_grid()` and duplicates part of `CoordinateScene`. That is acceptable (model-local duplication between features) and only runs once per `build()`.

---

# PyVista-Specific Recommendations

## Preserve and reuse actors

In this project the adapter owns actors; scenes only know names. `PyVistaRenderer.add_mesh()` replaces an existing actor with the same name, and `set_transform()`/`set_color()` look the actor up with `plotter.actors[name]`. Prefer that over keeping raw actor handles in scenes:

```python
renderer.add_mesh(mesh, MeshDisplay("cube", "#87cefa"))
renderer.set_transform("cube", transform)
```

Outside the adapter (for a quick experiment) the raw PyVista form is:

```python
cube_actor = plotter.add_mesh(cube_mesh, color="dodgerblue")
```

Then update the actor rather than calling `add_mesh()` repeatedly.

The object registry is the set of named actors (`plotter.actors`) plus each simulation's own state list (`BouncingSimulation.squares`, `ExplodingScene.cubes`). Keep both in sync: every `renderer.remove(name)` must match a removal from the simulation list (collisions in `step()` already do this, and `dispose()` clears both). Verify with a long-run test that `len(plotter.actors)` stays bounded.

## Use low-complexity geometry for simple objects

A cube needs very little geometry. Do not represent a square/cube using an unnecessarily dense mesh.

Current geometry: `build_square()` (4 points, 1 face), `pv.Cube()` (shared by all exploding cubes), grid/axes as line cells, one 32×32 sphere (`SPHERE_SEGMENTS`).

For basic objects:

- Use `pv.Cube()` for cubes.
- Use `pv.Plane()` or a minimal quad (as `build_square()` does) for flat squares.
- Use low-resolution spheres only when spheres are required. If the 32×32 boundary sphere costs measurable time, try a lower `SPHERE_SEGMENTS` (for example 24) and compare.
- Avoid subdivision, smoothing, high-resolution geometry, textures, and expensive transparency unless visually necessary.
- Keep the grid as one `PolyData` with line cells (as `build_grid()` does) instead of many actors. Do not create thousands of line segments.
- `add_label()` uses `plotter.add_point_labels()` for 10 static labels on the 2D axes. Keep these static; labels are expensive to update per frame.

## Reduce expensive visual effects during animation

Disable or minimize costly rendering features while objects are moving:

- Anti-aliasing, if FPS is low.
- Screen-space ambient occlusion.
- Shadows.
- Transparency and overlapping translucent objects. The boundary sphere uses `opacity = 0.15` (`SPHERE_OPACITY`) and is drawn over every cube; test with `opacity=1.0`/`wireframe` only to see its cost.
- High-resolution textures.
- Complex physically based rendering.
- Edge overlays on very large numbers of objects.
- Dynamic labels or text objects updated every frame.

A useful approach is to render in a lower-quality interactive mode during movement, then restore visual quality when animation stops. Implement quality switching in `PyVistaRenderer` (a new `SceneRenderer` method), not in a scene, and check which options your installed `pyvista`/`trame-pyvista` version supports before using them.

## Keep the camera stable while profiling

Camera changes can trigger additional rendering work. During initial performance analysis:

- Use a fixed camera.
- Disable automatic camera resets.
- Do not call `reset_camera()` per frame. The project calls `show_orthographic()` / `show_orbit()` only in `build()`; keep it that way.
- Avoid recalculating bounds repeatedly. `PyVistaCamera.set_radius_limits()` also resets the clipping range; call it only on slider change (`set_sphere_scale`), not per frame.
- Call `reset_camera()` only after loading/replacing the scene or when a user explicitly requests it.
- Remember that right-drag orbit and wheel zoom are server events (see Architecture Notes), so they will cost renders while profiling. Do not orbit during a measurement run.

---

# Trame and trame-vtk Recommendations

## Use a single persistent VTK view

Create the trame/VTK view once per page. Do not recreate it after each movement update.

In this project `PageHost._mount()` creates two views (`plotter_ui`, via `app._view`) when a page is entered and `PageHost.leave()` closes the plotters and clears the layout when the user switches page. Within a page the views must remain persistent, and per-frame code must only call `view.update` through `PageHost.refresh_views()`.

Check that switching pages repeatedly (`coord_2d` ↔ `cubes_3d`) does not leak plotters, timers, or registered callbacks (`TickRegistry.tick_count`, `AsyncFrameTimer.is_running`).

## Avoid excessive state synchronization

Do not push large Python state objects or full geometry data to the client for every frame.

Prefer:

- Small, targeted changes.
- Updating actor transforms or point positions.
- One state update per visual frame.
- Debouncing UI events such as sliders, window resizing, and mouse events.

Current behavior to fix: `PageHost._on_tick()` runs `on_frame` (`app._sync_status`), which writes `square_status`, `cube_exists`, `cube_status`, `exploding_status` and calls `state.flush()` **every tick**, even when no value changed. Compare with the previous strings/values and flush only on change.

Avoid emitting multiple updates for the same frame:

```python
# Inefficient: multiple independent render/sync operations
update_position()
update_rotation()
update_color()
render()
sync()
```

Prefer:

```python
# Better: apply all changes, then request one render/sync
update_position()
update_rotation()
update_color()
render_once()
```

In this code base that means: scenes only mutate actors in `step()`; the page host renders each plotter once and calls `view.update()` once per plotter per tick. Slider handlers in `app.py` (for example `_scale_square`, `_set_sphere`, `_set_color`) call `refresh_views()` immediately, so a fast drag renders on every change. See the slider section below.

## Camera navigation is server-side here

Mouse-driven camera controls such as rotate, pan, and zoom would be handled by the VTK/trame client view in a client-side view. This project uses a server-side view with a custom VTK interactor style (`RightDragOrbitStyle`), so every right-drag and wheel event is a server round-trip plus a render.

- Keep left-button handling minimal: `OnLeftButtonDown/Up` are no-ops and the click observer (`_bind_left_click`) only calls the handler on press. Do not add left-drag work.
- Do not send mouse-move events to Python unless the server needs them for picking (`RayPicker.pick_xy_plane` / `pick_sphere`).
- If orbit latency is the bottleneck, evaluate a lower interactive image quality, a lower orbit render rate, or a client-side view as a separate, measured change.

Browser hardware acceleration is most useful when the browser handles interactive camera navigation locally. That is not the case with the current server-rendered view, so verify rather than assume it.

## Avoid high-frequency UI-driven updates

The sliders (`coord_scale`, `max_squares`, `square_speed`, `rotation_speed`, `cube_scale`, `sphere_scale`, `max_cubes`, `camera_speed`) are bound with `state.change(...)` in `app._wire_handlers()`. For sliders that trigger a render (`coord_scale`, `cube_scale`, `sphere_scale`, `cube_color`), do not force a heavy render for every tiny slider change unless necessary.

Use one of these strategies:

- Throttle updates to 20–30 updates/second.
- Debounce updates until the user pauses movement.
- Update a lightweight preview during drag and commit the final value afterward.
- Combine position changes with the animation frame scheduler: set a "dirty" flag in the handler and let the next timer tick render.

---

# Rendering Modes by Object Count

Project limits: bouncing squares ≤ 40 (`MAX_MAX_SQUARES`), exploding cubes ≤ 100 (`MAX_MAX_CUBES`), one cube in the single-cube feature. Both pages stay in the **small** to **low-medium** range, so per-object actors are the right default. Benchmark the maximum values (40 squares, 100 cubes) before changing this.

## Small scene: 1–50 moving squares/cubes

Recommended approach:

- One reusable mesh per object (`build_square()`, `build_unit_cube()`).
- One actor per object.
- Update actor transforms with `SceneRenderer.set_transform()` (`actor.position`/`orientation`/`scale`).
- Render at 30 FPS first, then 60 FPS if profiling shows headroom.

This is simple, readable, and normally performant. It covers the squares page and the default exploding-cube settings.

## Medium scene: 50–500 moving objects

Recommended approach:

- Test individual actor transforms first (the exploding page at `max_cubes = 100` is here).
- Avoid labels and expensive effects. Check the translucent sphere first.
- Batch static content (grid, axes are already single meshes).
- Consider glyphs if actor overhead becomes measurable.
- Limit the update rate to a stable FPS.

## Large scene: 500+ moving objects

Not a current requirement. If the caps are ever raised, recommended approach:

- Avoid one actor per object when possible.
- Use points, glyphs, instancing, or batched polydata, behind the `SceneRenderer` port.
- Reduce geometry resolution.
- Update NumPy point arrays in bulk.
- Minimize per-object Python loops.
- Consider a client-side VTK.js-oriented view (`plotter_ui` client mode) when browser-side GPU rendering is required.

---

# NumPy and Simulation Performance

If positions are calculated in Python loops for many objects, simulation code can become the bottleneck even before rendering.

Current state: `Vec3` is a frozen slotted dataclass (`math_types.py`), `SquareState` and `ExplodingCube` are frozen dataclasses, and each step creates new instances (`dataclasses.replace`, `Vec3.added`, `Vec3.scaled`) plus an O(n²) pair test (`removal_order`, `collect_collision_indexes`). That is clean and testable. For n ≤ 100 it is usually far cheaper than rendering, so **profile first**.

If profiling shows the simulation matters, keep the architecture rules: simulation code may use NumPy but not PyVista/VTK, must use the injected `rng`, and must keep the same public results (`SquareStep`, `StepResult`) so the existing tests still pass. A vectorized collision test is the most valuable candidate:

```python
import numpy as np

positions = np.zeros((object_count, 3), dtype=np.float64)
velocities = np.zeros((object_count, 3), dtype=np.float64)

def step(positions: np.ndarray, velocities: np.ndarray, dt: float) -> None:
    positions += velocities * dt  # in place
```

Avoid per-frame allocations where possible:

```python
# Avoid: repeatedly allocating new arrays inside the animation loop
new_positions = positions + velocities * dt

# Prefer in-place updates
positions += velocities * dt
```

Do not use module-level `global` arrays or `np.random` globals. Keep state inside a class and pass the `random.Random` instance (or a seeded `numpy.random.Generator` built in the composition root) into it.

Also keep the sub-stepping in `BouncingSquaresScene._substeps()` (`MAX_SUBSTEP_SECONDS = 0.02`). It protects walls and collisions after a long frame and should not be removed to save time. Lowering FPS makes substeps more likely.

Profile before optimizing. Use `cProfile` or targeted timing (`FrameStats` above) to determine whether time is spent in simulation, VTK rendering, trame synchronization, or browser display.

---

# Coordinate System Recommendations

For the coordinate system and the bouncing-squares section (both live in the same world, `-10` to `10`, on `z = 0`):

- Create coordinate axes once (`build_axis_line`).
- Use a simple grid as the XY coordinate plane (`build_grid`, one `PolyData`).
- Keep grid density modest. The tick step is `1` (`TICK_STEP`), giving 21 × 2 lines.
- Avoid dynamically rebuilding tick marks, labels, or grids.
- Keep labels static (`LABEL_ANCHORS`: `-10, -5, 0, 5, 10`).
- Set fixed world bounds (`HALF_EXTENT`).
- Use a 2D orthographic camera (`PyVistaCamera.show_orthographic()`, `enable_parallel_projection()`, `parallel_scale`). It is already used.

For the 2D sections the project already uses:

- A fixed Z value for all squares (`z = 0`, `Transform` only rotates around Z).
- A parallel-projection camera.
- A single plane/grid for the coordinate system.

Consider minimal lighting/shading for the flat squares and grid (for example disabling lighting on those actors) if profiling shows shading cost. The 3D pages (`cubes_3d`) keep a perspective orbit camera (`show_orbit`, `disable_parallel_projection`) with zoom limits (`CAMERA_LOWER_RADIUS`, `camera_upper_radius`).

---

# Debugging Checklist for Low FPS

Inspect these issues in order:

1. Is the application creating meshes, actors, plotters, or views each frame? (Check `BouncingSquaresScene.step`, `ExplodingScene.step`, `CubeScene.step`, and `PageHost._on_tick`.)
2. Is `plotter.clear()` / `renderer.clear()` called during animation? It should only run in `dispose()`.
3. Are old actors accumulating in the renderer? Compare `len(plotter.actors)` with the simulation counts over a long run.
4. Is the scene being fully rebuilt instead of transforming existing actors? (Page switching rebuilds by design; nothing else should.)
5. Is rendering called multiple times for one logical frame? (Scene `step()` → `refresh()` and `PageHost.refresh_views()`; slider handlers that call `refresh_views()`.)
6. Is the update loop running faster than the renderer or browser can display? (`FRAME_SECONDS = 1/60` with two server-rendered plotters.)
7. Is a blocking loop preventing trame from processing events? (`AsyncFrameTimer` awaits `sleep`; a slow `plotter.render()` still blocks the event loop because it runs synchronously.)
8. Are static axes/grids/text being recreated repeatedly?
9. Are there too many actors or too much geometry? (≤ 100 cubes, 32×32 sphere, label actors.)
10. Are transparency (sphere `opacity = 0.15`), shadows, anti-aliasing, or high-resolution meshes active?
11. Is Python position calculation slow due to per-object loops? (`step_simulation`, `removal_order`.)
12. Is `state.flush()` called every tick from `_sync_status`?
13. Is network/server-to-browser communication the bottleneck? (Image size, remote vs. local.)
14. Is the browser actually using GPU acceleration for compositing? Check `chrome://gpu` (or the browser's equivalent). Remember scene rendering is on the server in this project.
15. Does performance differ between local and remote usage?
16. Does the `cubes_3d` page become slower after many page switches (leaked plotters or timers)?

---

# Acceptance Criteria

The implementation should meet these criteria:

- No new `Plotter`, trame view, mesh, or actor is created per animation frame. Actors are only added on spawn/build and removed on collision/dispose.
- Static elements are built once (`build()`).
- Moving objects update through actor transforms (`set_transform`) or efficient in-place mesh/point updates.
- Rendering occurs no more than once per animation tick per plotter, and `state.flush()` runs only when a status value changed.
- The animation loop does not block the trame event loop (`AsyncFrameTimer` pattern).
- FPS is displayed or logged during development (`FrameStats` with an injected clock, `logging` only).
- The target FPS is stable rather than briefly high and then degrading.
- Memory use and `len(plotter.actors)` do not continuously increase during a long animation run or repeated page switches.
- The expected maximum scene (40 squares on `coord_2d`, 100 cubes on `cubes_3d`) is profiled locally in the target browser.
- Browser hardware acceleration status is verified rather than assumed, and the report states whether rendering was server-side or client-side.
- The architecture rules hold: no PyVista/VTK import in math, simulation, effects, or scene modules; adapters own all plotter calls; new code uses injected `clock`/`rng`.
- Validation passes from `python3.13/`: `ruff check src tests`, `ruff format --check src tests`, `mypy`, and `pytest` (coverage ≥ 90%).

