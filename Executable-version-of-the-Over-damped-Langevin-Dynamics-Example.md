The `odld` example within the `$WEST_ROOT/lib/examples` folder provides a prototype weighted ensemble (WE) simulation of over-damped Langevin dynamics along a one-dimensional progress coordinate. This example utilizes a custom propagator (`odld_system.py`) that generates the sampling directly through the Python interface. This approach is especially efficient for simulating this simple system, where the overhead of starting up an external program is large compared to the actual cost of computing the trajectory segment.

The custom propagator implemented within `odld_system.py` defines a class that inherits from `WESTPropagator` and provides the following three required methods:

* `get_pcoord(self, state)`: Get the progress coordinate of the given basis or initial state.
* `gen_istate(self, basis_state, initial_state)`: Generate a new initial state from the given basis state. This method is optional if `gen_istates` is set to `False` in the propagation section of the configuration file, which is the default setting.
* `propagate(self, segments)`: Propagate one or more segments, including any necessary per-iteration setup and teardown for this propagator.

