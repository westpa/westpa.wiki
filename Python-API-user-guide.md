# Abstract

This document describes a new Python API for setting up, running, and analyzing WESTPA simulations. An implementation is available in the [`python-api`](https://github.com/westpa/westpa/tree/python-api) branch.

Like OpenMM's Python API, the new API built around a `Simulation` class. Configuring, initializing, and running a simulation follows a pattern like this:
```python
import westpa

sim = westpa.Simulation(**config)
sim.initialize(states)
sim.run(n_iters)
```


# Rationale