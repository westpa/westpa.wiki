* Getting config parameters from YAML file
* Available callback hooks
* Registering callbacks

'''Figure 1 | Key steps of running a weighted ensemble simulation within the WESTPA framework.''' Upon initialization of the WESTPA environment and trajectories, the simulation manager controls the execution of a weighted ensemble simulation, including dynamics propagation using a selected dynamics engine via the work manager. Trajectories and progress coordinates are consolidated by the segment manager before subsequent uses by the simulation manager and HDF5 data manager. The Plugin manager can be used to initiate callbacks at certain time points during the simulation.

[[https://raw.githubusercontent.com/westpa/westpa/gh-pages/images/westpa_map_dev.png|alt=octocat]]