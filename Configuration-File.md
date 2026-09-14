# Configuration File Reference
 
This page documents the YAML configuration file used to set up a simulation run. Each section below corresponds to a top-level key in the file.
 
## `simulation.domain`
 
Defines the simulation domain size in voxels.
 
| Field | Description |
|---|---|
| `Nx` | Number of voxels in the x direction |
| `Ny` | Number of voxels in the y direction |
| `Nz` | Number of voxels in the z direction. **Must be set to 1** — the 3D solver is not available in the current version. |
 
## `physics`
 
Defines the reference state used by the solver.
 
| Field | Description |
|---|---|
| `temperature` | Reference temperature (K) |
| `GasConstant` | Specific gas constant |
| `pressure` | Reference pressure (Pa) |
| `density` | Reference density (kg/m³) |
| `gamma` | Ratio of specific heats |
| `viscosity` | Dynamic viscosity |
| `cv` | Specific heat capacity |
 
## `domain`
 
Defines the physical size of the domain, in millimeters.
 
| Field | Description |
|---|---|
| `mx` | Minimum x extent (mm) |
| `px` | Maximum x extent (mm) |
 
## `general_boundaries`
 
| Field | Description |
|---|---|
| `boundary_enable` | Enables/disables boundary handling |
| `default_boundary` | Enables the built-in default boundary (see [`wedge`](#wedge)) |
| `nozzle_flow` | Enables the nozzle flow boundary. In the dev build, nozzle flow is defined as a separate boundary from the default boundary. |
 
## `wall_boundaries`
 
Defines the boundary condition type applied in the x and y directions.
 
| id | Meaning |
|---|---|
| `0` | Periodic boundary |
| `1` | Dirichlet BC |
| `2`–`4` | Experimental BCs (e.g. pressure outlets) |
 
> **Recommended:** use only `0` or `1`. IDs 2–4 are experimental and not yet validated.
 
## `boundary_files`
 
Paths to precomputed boundary data.
 
| Field | Description |
|---|---|
| `boundary` | Path to the boundary geometry file (`.bin`) |
| `normals` | Path to the boundary normals file (`.bin`) |
 
## Top-level flow parameters
 
| Field | Description |
|---|---|
| `v_inf_x` | Freestream velocity in x, in lattice units. Note: the speed of sound at the default reference temperature is 1.0 in lattice units (T_MAX = 0.698). |
| `T_MAX` | Reference temperature in lattice units, corresponding to `physics.temperature`. |
| `riemann` | Set to `true` to run a generic Riemann problem instead of a standard simulation. |
 
## `shock`
 
Defines a shock/discontinuity along the x-axis.
 
| Field | Description |
|---|---|
| `P_ratio` | Pressure ratio across the shock |
| `T_ratio` | Temperature ratio across the shock |
| `location` | Shock location (voxels) |
| `trigger` | Trigger threshold |
| `trigger2` | Secondary trigger threshold |
| `trigger3` | Tertiary trigger threshold |
 
## `render_window`
 
Dimensions (in voxels) of the rendering window used when exporting field visualizations to MP4.
 
| Field | Description |
|---|---|
| `x` | Render window width |
| `y` | Render window height |
 
## `events`
 
`EXT` is a **mandatory** event. It ends the simulation at a given *physical* simulation time (µs), measured from the start of the run.
 
```yaml
events:
  EXT:
    time: 5
```
 
## `capture_events`
 
Defines events at which field data is exported to HDF5.
 
- The `EXT` capture event behaves like the regular `EXT` event, except its time is measured **from the moment a shock/density discontinuity impacts the point defined by the default boundary's `noseX`/`noseY` position**, not from the start of the simulation.
- You can define as many additional capture events as needed (`event1`, `event2`, ...). Each is measured in µs.
- Output files are saved as `<event_time>.hdf5`.
```yaml
capture_events:
  event1:
    time: 151
  EXT:
    time: 5
```
 
## `output`
 
| Field | Description |
|---|---|
| `path` | Output directory for rendered videos. **Do not modify.** |
 
## `runtime.solver`
 
Debugging/runtime configuration for the CUDA kernels. **Do not modify.**
 
| Field | Description |
|---|---|
| `alphaMode` | — |
| `kernel_debug` | — |
| `Dynamic_weights` | — |
 
## `wedge`
 
Configuration for the default boundary, a wedge shape. Only used if `general_boundaries.default_boundary` is `true`.
 
| Field | Description |
|---|---|
| `width` | Wedge width, in voxels |
| `height` | Wedge height, in voxels |
| `char_height` | Characteristic height, in mm |
| `noseX` | Position of the wedge nose along x, as a percentage (0–1) of the domain |
| `noseY` | Position of the wedge nose along y, as a percentage (0–1) of the domain |
 
## `bc_scale`
 
Scaling factor applied to boundary conditions.
 
## `fields_to_rasterize`
 
A list of fields to rasterize into video files using ffmpeg. Each entry (`field1`, `field2`, ...) defines one output video.
 
### Field IDs
 
| id | Field |
|---|---|
| `0` | Density gradient |
| `1` | Density |
| `2` | Pressure |
| `3` | Temperature |
| `4` | Mach number |
| `5` | u (x-velocity) |
| `6` | v (y-velocity) |
 
> By default, results are output in **lattice units**.
 
### Entry fields
 
| Field | Description |
|---|---|
| `id` | Field ID to rasterize (see table above) |
| `min` | Minimum value for the color scale |
| `max` | Maximum value for the color scale |
| `autoset` | If `true`, automatically determines `min`/`max` instead of using the specified values |
| `output` | Output filename for the rendered video |
 
Example:
 
```yaml
fields_to_rasterize:
  field1:
    id: 0
    min: 0.05
    max: 0.00
    autoset: false
    output: "density_grad.mp4"
```
 