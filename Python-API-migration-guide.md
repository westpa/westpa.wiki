This document describes how to set up and run a simulation using the new Python API included in WESTPA 2026 ("3.0"). It assumes familiarity with the corresponding parts of the command-line interface (`w_init`, `w_run`, etc.) and the `executable` propagator.

## Key concepts

In the Python API, propagation and other "per-segment" simulation routines are represented by operations on `Segment` objects. Rather than retrieving per-segment data from environment variables, e.g.:
```sh
echo $WEST_PARENT_ID
```
data is accessed via attribute lookup:
```python
print(segment.parent_id)
```

## Configuring a simulation

A `Simulation` object represents a fully configured WE simulation. Here "configuration" includes options that on the command line would be specified via the `--rcfile`, `--bstate`/`--tstate`, and `--work-manager` arguments.


## Initializing a simulation

...



