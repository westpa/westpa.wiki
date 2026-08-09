This document describes a new Python API for setting up, running, and analyzing WESTPA simulations. An implementation is available in the [`python-api`](https://github.com/westpa/westpa/tree/python-api) branch.

# Key concepts

## States

A [`State`](https://westpa-python-api.readthedocs.io/en/latest/api/core_types.html#westpa.State) represents a specific configuration of the model being simulated. The coordinates of a state may be specified explicitly:
```python
state = westpa.State(coord=[0.0, 0.0])
```
or by reference to an external file:
```python
state = westpa.State(file='/path/to/file.xyz')
```
The choice of parameterization depends on the [propagator](#propagators).

## Segments

Trajectory segments are described by [`Segment`](https://westpa-python-api.readthedocs.io/en/latest/api/core_types.html#westpa.Segment) objects. These have two new attributes, `initial_state` and `final_state`, which make explicit where in state space a segment starts and ends.

## Propagators

A propagator is a callable that takes a set of unpropagated segments, propagates the segments forward in time, and returns the propagated segments. 

The API provides one built-in propagator type, `OpenMMPropagator`. Custom propagator types can be defined by subclassing the `Propagator` base class, which provides helpful machinery for reproducible random number generation and performance profiling. The following code snippet 



## Simulations

Like OpenMM's Python API, the new API built around a `Simulation` class. Configuring, initializing, and running a simulation follows a pattern like this:
```python
sim = westpa.Simulation(**options)
sim.initialize(states)
sim.run(n_iters)
```
