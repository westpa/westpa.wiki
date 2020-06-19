If you are interested in developing a WESTPA plugin, please see the following as examples:
* [[Adaptive Voronoi binning scheme|https://github.com/westpa/westpa/tree/master/src/westext/adaptvoronoi]]
* [[WE-based string method|https://github.com/westpa/westpa/tree/master/src/westext/stringmethod]]. Instructions and examples for using this plug-in are provided [[here|https://stringmethodexamples.readthedocs.io/en/latest/]].

Still to document:
* Getting config parameters from YAML file
* Available callback hooks
* Registering callbacks

'''Figure 2 | Key steps of running a weighted ensemble simulation within the WESTPA framework.''' Upon initialization of the WESTPA environment and trajectories, the simulation manager controls the execution of a weighted ensemble simulation, including dynamics propagation using a selected dynamics engine via the work manager. Trajectories and progress coordinates are consolidated by the segment manager before subsequent uses by the simulation manager and HDF5 data manager. The Plugin manager can be used to initiate callbacks at certain time points during the simulation.

[[https://raw.githubusercontent.com/westpa/westpa/gh-pages/images/westpa_map_dev.png|alt=octocat]]
