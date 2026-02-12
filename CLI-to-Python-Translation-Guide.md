This document aims to help users familiar with the command-line interface (`w_init`, `w_run`, etc.) transition to the Python API introduced in WESTPA 2026.

## Configuring a simulation

In the CLI, the propagator, bin mapper, and other run-time configuration options are specified in a [`west.cfg`](https://github.com/westpa/westpa/wiki/Configuration-File) file (as it is typically named). A minimal `west.cfg` file might look something like this:
```yaml
west:
  propagation:
    propagator: executable
  executable:
    propagator:
      executable: /path/to/runseg.sh
```

```python
simulation = westpa.Simulation(
    propagator=westpa.ExecutablePropagator('/path/to/runseg.sh')
)
```

### Binning

```yaml
west:
  system:
    system_options:
      pcoord_ndim: 1
      pcoord_len: 2
      pcoord_dtype: float32
      bins:
        type: MABBinMapper
        nbins: [10]
      bin_target_counts: 5
```

```python
simulation = westpa.Simulation(
    bin_mapper=westpa.MABBinMapper(nbins=[10]),
    bin_target_counts=5,
)
```

