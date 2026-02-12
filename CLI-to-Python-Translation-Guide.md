This document aims to help users familiar with the command-line interface (`w_init`, `w_run`, etc.) transition to the Python API introduced in WESTPA 2026.

## Configuring a simulation

In the CLI, the propagator, bin mapper, and other configuration options are specified in a [`west.cfg`](https://github.com/westpa/westpa/wiki/Configuration-File) file (as it is often named). A minimal `west.cfg` file might look something like this:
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
  propagation:
    max_total_iterations: 100
    propagator: executable
  data:
    west_data_file: west.h5
    data_refs:
      segment:       $WEST_SIM_ROOT/traj_segs/{segment.n_iter:06d}/{segment.seg_id:06d}
      basis_state:   $WEST_SIM_ROOT/bstates/{basis_state.auxref}
      initial_state: $WEST_SIM_ROOT/istates/{initial_state.iter_created}/{initial_state.state_id}.rst
  executable:
    propagator:
      executable: $WEST_SIM_ROOT/westpa_scripts/runseg.sh
    get_pcoord:
      executable: $WEST_SIM_ROOT/westpa_scripts/get_pcoord.sh
```

```python
simulation = westpa.Simulation(
    propagator=westpa.ExecutablePropagator('/path/to/runseg.sh')
    bin_mapper=westpa.MABBinMapper(nbins=[10]),
    bin_target_counts=5,
)
```

