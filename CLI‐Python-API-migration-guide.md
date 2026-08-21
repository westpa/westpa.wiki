This guide provides a mapping between WESTPA's existing command-line interface (CLI) and the new Python API. For a detailed description of the both, see the [reference guide](https://westpa.readthedocs.io/en/python-api).

**Installation:** The API is currently under development in the [`python-api`](https://github.com/westpa/westpa/tree/python-api) branch. To install a version for testing:
```
git clone https://github.com/westpa/westpa.git -b python-api
pip install ./westpa
```

**See also:** The [`westpa-api-workshop`](https://github.com/jpthompson17/westpa-api-workshop) repo contains an [example](https://github.com/jpthompson17/westpa-api-workshop/tree/main/examples/basic-nacl) (updated since the workshop) of how to use the new API to configure, initialize, and run a WESTPA simulation in a single Python script.


# Propagators and progress coordinates

## Command-line interface

In WESTPA 2.0, a propagator must implement at least two subroutines: 

- *propagator* &ndash; Propagate a batch of segments forward in time, and assign their progress coordinates.
- *get_pcoord* &ndash; Assign progress coordinates to a given initial state.

In the CLI these routines are typically implemented by external scripts that communicate with WESTPA via the `executable` interface, for example:

```yaml
# west.cfg
west:
  propagation:
    propagator: executable
  executable:
    propagator:
      executable: $WEST_SIM_ROOT/westpa_scripts/runseg.sh
    get_pcoord:
      executable: $WEST_SIM_ROOT/westpa_scripts/get_pcoord.sh
```
The `executable.propagator` script (`runseg.sh`) provides a per-segment implementation of the *propagator* routine. Each script has a "signature" enforced by the requirement that it read and write certain files specified by environment variables; schematically:
```
propagator : (WEST_CURRENT_SEG_DATA_REF, WEST_PARENT_DATA_REF) -> WEST_PCOORD_RETURN
get_pcoord : (WEST_STRUCT_DATA_REF,) -> WEST_PCOORD_RETURN
```
where variables that are not strictly necessary (e.g., `WEST_RAND128`) have been omitted.

## Python API

In the new Python API, progress coordinates are only assignable to segments&mdash;not states. Hence there is no equivalent of the *get_pcoord* routine. Moreover, the *propagator* routine is scoped differently: it is only responsible for propagating segments forward in time, not assigning their progress coordinates (though it may do both). The API introduces a new routine, *pcoord_calculator*, for computing the progress coordinates of a given segment. 

The *propagator* and *pcoord_calculator* routines are each implemented by a [callable](https://docs.python.org/3/glossary.html#term-callable) with a particular signature:
```python
from collections.abc import Sequence, Iterable
from numpy.typing import ArrayLike
from westpa import Segment

def propagator(segments: Sequence[Segment]) -> Iterable[Segment]:
    ...

def pcoord_calculator(
    segment: Segment,
    parent: Segment | None,
) -> ArrayLike | tuple[ArrayLike, dict]:
    ...
```

Propagators may be defined using ordinary functions (see below). For convenience and code reusability, however, it is recommended that propagators (really, propagator types) be defined by subclassing the [`Propagator`](https://westpa.readthedocs.io/en/python-api/api/propagators.html#westpa.Propagator) base class, which automates failure detection, performance timing, and reproducible random seeding.

### The *propagator* routine

A propagator processes a batch of [`Segment`](https://westpa.readthedocs.io/en/python-api/api/core_types.html#westpa.Segment) objects. It acts on each object by reading its `initial_state` (a [`State`](https://westpa.readthedocs.io/en/python-api/api/core_types.html#westpa.State) object) and setting its `final_state`. The propagator determines, by way of its implementation, whether the coordinates of the initial and final states are stored in memory (using the *coord* parameter) or in an external file (using the *file* parameter).

To illustrate, the following propagator simulates a random walk on the integers:
```python
import numpy as np
import westpa

def propagate_random_walk(segments, p=0.5, steps=1, seed=None):
    rng = np.random.default_rng(seed)
    deltas = rng.choice([1, -1], p=p, size=(len(segments), steps)).sum(axis=1)

    for segment, delta in zip(segments, deltas):
        initial_coord = segment.initial_state.coord
        segment.final_state = westpa.State(coord=initial_coord + delta)
       
    return segments
```
Here, the coordinates are stored using the *coord* parameter (a 1-D array of numeric type), so for example the state at the origin is given by:
```py
state = westpa.State(coord=[0])
```

Alternatively, the coordinate data may be stored on disk. In the following revised example, the coordinates are stored in NumPy `.npy` files:
```python
from os.path import abspath

def propagate_random_walk(segments, p=0.5, steps=1, seed=None):
    rng = np.random.default_rng(seed)
    deltas = rng.choice([1, -1], p=p, size=(len(segments), steps)).sum(axis=1)

    for segment, delta in zip(segments, deltas):
        initial_coord = np.load(segment.initial_state.file)

        final_state_file = abspath(f"{segment.n_iter}-{segment.seg_id}.npy")
        np.save(final_state_file, initial_coord + delta)
        segment.final_state = westpa.State(file=final_state_file)
       
    return segments
```
In this case, a state at the origin would be created by saving the array `[0]` to a file, then passing the file path to the *file* parameter, for example:
```python
state_file = abspath('state.npy')
np.save(state_file, [0])
state = westpa.State(file=state_file)
```

The *coord*-based approach is suitable for low-dimensional models (e.g., Brownian dynamics on the Mueller potential), while the *file*-based approach makes sense for high-dimensional models (production-scale molecular dynamics). Note that when *coord* is used, the (full) coordinates of any states used during a simulation will be written the `west.h5` data file.

### The *pcoord_calculator* routine

...

# Configuring a simulation

In the Python API, configuration options are passed as keyword arguments to the [`Simulation`](https://westpa.readthedocs.io/en/python-api/api/simulations.html#westpa.Simulation) constructor:
```python
import westpa

sim = westpa.Simulation(**kwargs)
```
Two arguments, *datafile* and *propagator*, are required, but for the sake of illustration, we ignore this detail in the comparisons below.

## Data storage

<table>
<tr>
<th>Command-line interface</th>
<th>Python API</th>
</tr>

<tr>
<td>

```yaml
west:
  data:
    west_data_file: west.h5
```

</pre>
</td>
<td>

```python
sim = westpa.Simulation(
    datafile='west.h5',
)
```

</td>
</tr>
</table>

## Binning

<table>
<tr>
<th>Command-line interface</th>
<th>Python API</th>
</tr>

<tr valign="top">
<td>

```yaml
west:
  system:
    system_options:
      bins:
        type: MABBinMapper
        nbins: [10]
      bin_target_counts: 5
```

</pre>
</td>
<td>

```python
sim = westpa.Simulation(
    bin_mapper=westpa.MABBinMapper(nbins=[10]),
    bin_target_counts=5,
)
```

</td>
</tr>
</table>


# Initializing a simulation

Initiate five trajectories from each of two initial states:

<table>
<tr>
<th>Command-line interface</th>
<th>Python API</th>
</tr>
<tr>
<td>

```bash
w_init --bstate "1,0.4,state1.npz" \
       --bstate "2,0.6,state2.npz" \
       --segs-per-state 5
```

</pre>
</td>
<td>

```python
state1 = westpa.State(file=abspath("state1.npz"))
state2 = westpa.State(file=abspath("state2.npz"))
sim.initialize([state1, state2] * 5)
```

</td>
</tr>
</table>

Note that the state labels ("1", "2") and probabilities (0.4, 0.6) do not appear in the Python API example.
