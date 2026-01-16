This document describes how to set up and run a simulation using the Python API introduced in v2026. It assumes familiarity with the corresponding parts of WESTPA's command-line interface (`w_init`, `w_run`, etc.).

## Key concepts

In the Python API, propagation and other "per-segment" simulation routines are represented by operations on `Segment` objects. Rather than retrieving per-segment data from environment variables, e.g.:
```sh
echo $WEST_CURRENT_ITERATION
```
data is accessed via attribute lookup:
```python
print(segment.n_iter)
```

## Configuring a simulation

A `Simulation` object represents a fully configured WE simulation. Here "configuration" includes options that on the command line would be specified via the `--rcfile`, `--bstate`/`--tstate`, and `--work-manager` arguments.


## Initializing a simulation

...



