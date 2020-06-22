WESTPA and its default work manager is created to parallelize across multiple available threads by default. To call the default manager, one can use the following flags while initializing and running the simulation.

To initialize:

```w_init --work-manager=threads “$@” ```

To run:

```w_run --work-manager processes “$@”```
