WESTPA and its "Threads/Processes" work managers are created to parallelize across multiple available threads similar to the OS threading model. To call the manager, one can use the following flags while initializing and running the simulation.

To initialize:

```w_init --work-manager=threads “$@” ```

To run:

```w_run --work-manager processes “$@”```
