This document describes how to set up and run a simulation using the Python API introduced in v2026. It assumes familiarity with the corresponding parts of WESTPA's command-line interface (`w_init`, `w_run`, etc.).

### Propagation

In the Python layer, dynamics propagation and other "per-segment" routines are represented by operations on `Segment` objects. Many of the environment variables provided by the `executable` propagator have corresponding `Segment` attributes:

| Environment variable | `Segment` attribute |
|---|---|
| WEST_CURRENT_ITERATION | `n_iter` |
| WEST_CURRENT_SEG_ID | `seg_id` |
| WEST_CURRENT_SEG_INITPOINT_TYPE | `initpoint_type` |
| WEST_PARENT_ID | `parent_id` |

## Configuring a simulation

A `Simulation` object represents a fully configured WE simulation. Here "configuration" includes options that on the command line would be specified via the `--rcfile`, `--bstate`/`--tstate`, and `--work-manager` arguments.


## Initializing a simulation

...



