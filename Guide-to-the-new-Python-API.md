This guide introduces the features of the new Python API available in the [`python-api`](https://github.com/westpa/westpa/tree/python-api) branch. It is intended for users familiar with WESTPA's command-line interface (`w_init`, `w_run`, etc.).

# Design patterns

Like OpenMM's Python API, the new API built around a `Simulation` class. Configuring, initializing, and running a simulation follows a pattern like this:
```python
import westpa

sim = westpa.Simulation(**config)
sim.initialize(states)
sim.run(n_iters)
```
