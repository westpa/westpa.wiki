### WESTPA on a Supercomputer
## Work Managers

WESTPA is capable of highly efficient scaling across supercomputing resources, and has been previously shown to exhibit nearly perfect scaling on up to 8000 CPU cores.  Scaling a WESTPA simulation up from a simple, single-node test run to the maximum available cores requires the use of the ZeroMQ (ZMQ) work manager, a built-in task distribution system.  Work managers in WESTPA are responsible for 'farming out' calculations/tasks to as many resources as available.  For example, simulation segments ('walkers', 'trajectory walkers') in an iteration are able to run independently of each other, and given enough computing resources, could all be run at once.

It is important to note that setting up a WESTPA simulation on a computing node is a separate task from ensuring that you are performing the appropriate calculations (i.e., that your progress coordinates calculations are correct, or that your bins are suitable for the process you are simulating), or whether your dynamics engine is coupled correctly to WESTPA, i.e., your new segments are propagated correctly from the previous iteration, and that your propagator (typically runseg.sh) can load the dynamics executable (pmemd or sander for AMBER, gmx mdrun for GROMACS, etc).

Many of the analysis tools built in to WESTPA are also capable of being run in parallel.  Kinetics calculations and statistical analysis, such as those in w_direct or w_reweight, can be computationally expensive due to the nature of the Monte Carlo bootstrap, and so distributing tasks across multiple compute nodes can greatly improve calculation time.

There are multiple work managers built in to WESTPA, including:

* "Serial": this work manager simply runs each task it is given, one at a time.  Suitable for tutorials, 'fast' analysis of simulations, debugging dynamics issues, or utilization of the ODLD propagator.
* "Threads/Processes": work managers which utilize the OS threading model to run across multiple nodes on one machine.  Suitable for systems which are not suitable for multi-node computing, or analysis run locally.  1 to N threads can be spawned.
* "ZMQ": spawns a ZeroMQ server and multiple clients, and runs N tasks on each client.  The number of clients, and the number of processes per client, can be specified at run time.

Typically