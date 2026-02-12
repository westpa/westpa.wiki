This document aims to help users familiar with the command-line interface (`w_init`, `w_run`, etc.) transition to the Python API introduced in WESTPA 2026.

## Configuring a simulation

When using the command-line tools, the propagator, bin mapper, and other simulation parameters are specified in the [`west.cfg`](https://github.com/westpa/westpa/wiki/Configuration-File) file. For example:
```yaml
west:
  system:
    system_options:
      bins:
        type: MABBinMapper
        nbins: [10]
      bin_target_counts: 5
```

In the Python API, these parameters are specified via the `Simulation` constructor:
```python
import westpa

simulation = westpa.Simulation(
    bin_mapper=westpa.MABBinMapper(nbins=[10]),
    bin_target_counts=5,
)
```

...
