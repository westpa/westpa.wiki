## Configuring a simulation

`west.cfg`
```yaml
west:
  system:
    system_options:
      bins:
        type: MABBinMapper
        nbins: [10]
      bin_target_counts: 5

```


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



