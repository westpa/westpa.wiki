This document describes how to set up and run a simulation using the Python API introduced in v2026. It assumes familiarity with the corresponding parts of WESTPA's command-line interface (`w_init`, `w_run`, etc.).

## Key concepts

In the Python API, core simulation routines (propagation, resampling, etc.) are represented by operations on `Segment` objects. Rather than retrieving and returning per-segment data via environment variables, e.g.:
```sh
echo $WEST_CURRENT_ITERATION
```
data is accessed via attribute lookup on a `Segment` object:
```python
print(segment.n_iter)
```

## Configuring a simulation

A `Simulation` object represents a fully configured WE simulation. Here "configuration" includes options that on the command line would be specified via the `--rcfile`, `--bstate`/`--tstate`, and `--work-manager` arguments.


## Initializing a simulation

...



