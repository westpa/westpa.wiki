The [[odld example|https://github.com/jeremyleung521/odld/tree/8f0b1cd9cce89ae8b6baa2a822d64189768a60d9]] provides a prototype weighted ensemble (WE) simulation of over-damped Langevin dynamics along a one-dimensional progress coordinate. This example utilizes a custom propagator (`odld_system.py`) that generates the sampling directly through the Python interface. This approach is especially efficient for simulating this simple system, where the overhead of starting up an external program is large compared to the actual cost of computing the trajectory segment.

The custom propagator implemented within `odld_system.py` defines a class that inherits from `WESTPropagator` and provides the following three required methods:

* `get_pcoord(self, state)`: Get the progress coordinate of the given basis or initial state.
* `gen_istate(self, basis_state, initial_state)`: Generate a new initial state from the given basis state. This method is optional if `gen_istates` is set to `False` in the propagation section of the configuration file, which is the default setting.
* `propagate(self, segments)`: Propagate one or more segments, including any necessary per-iteration setup and teardown for this propagator.

In contrast, the [[odld_exe|https://github.com/westpa/westpa/tree/850a665f760c3bd0b5ff4c878bd92601d435ab11/lib/examples/odld_exe]] example provides the executable propagator analog for the over-damped Langevin dynamics simulation. This example serves as a prototype for constructing a WESTPA simulation that calls an external dynamics engine for computing the trajectory segment. By direct comparison of `odld/` and `odld_exe/`, a beginner user can arrive at a better understanding of the steps required for setting up a new WESTPA simulation. We contrast the two setups below.

First, the `odld_exe/westpa_scripts` folder contains analogs of the three required methods defined in the custom propagator:

* `get_pcoord(self, state)` --> `get_pcoord.sh`
* `gen_istate(self, basis_state, initial_state)` --> `gen_istate.sh`
* `propagate(self, segments)` --> `runseg.sh`

The `runseg.sh` script stages the inputs, calls the external dynamics engine, and returns the progress coordinate. Two additional scripts, `post_iter.sh` and `tar_segs.sh`, are provided for performing any necessary post-iteration cleanup, such as compression of files. 

The external dynamics engine in this case is a Python program, `odld.py`, for integrating the one-dimensional over-damped Langevin equation. This executable is located within the upper-level `odld_exe/` fold and is adapted directly from the `propagate` method defined within the `odld_system.py` custom propagator. In this folder is also `system.py` for defining the bins and implementing datasets methods reference in the `west.cfg` configuration file.

With all inputs set up, the WESTPA execution proceeds identically to the custom propagator `odld/` example:

<pre>
./init.sh
./run.sh --work-manager=processes --n-workers=8
</pre>

where in the above we have requested the simultaneous execution of eight segments. If you compare the performance of the custom propagator to the executable propagator for such a simple system, you will see that it takes about 20 seconds to complete 100 iterations in `odld/` compared to about 6 hours for `odld_exe/`.  This dramatic slower performance of the executable propagator is due to the much slower I/O process overhead associated with launching an external dynamics engine relative to the execution time of each segment. In the custom propagator, data is exchanged directly in memory rather than having to go through the storage filesystem.  For more complex systems where the execution time of each trajectory segment is much longer than the overhead of launching the external program, the executable propagator provides a practical, generic, and extensible interface for calling any dynamics driver.

After completing WESTPA sampling, a user can analyze the data using the provided `analysis.ipynb` Python notebook that leverages the `w_ipa` automated, all-in-one analysis tool. The `w_ipa` tool will analyze the simulation by figuring out which bin each trajectory segment exists in, at each time point. Then the tool will calculate fluxes and estimate rate constants between the states. Options for this tool should be specified in the `analysis` section of the WESTPA configuration file `west.cfg`: 

<pre>
  analysis:
     # Settings for w_ipa, an interactive analysis program that can also automate analysis.
     directory: ANALYSIS      # specify the directory all analysis files should exist in.
     postanalysis: True       # should the routines for w_reweight be run?
     kinetics:                # general options for both kinetics routines.
       # Command line arguments with values should be specified as key: value (see below)
       # Command line arguments that are flags without values should be included as a list value
       # in the extra key (extra: [ 'disable-correl', 'disable-bootstrap' ])
       # These are global options for each scheme; individual schemes can have different values,
       # set in their respective section.
       step_iter: 10
       evolution: cumulative
       extra: [ 'disable-correl' ]
     analysis_schemes:        # Analysis schemes.  Required: name (TEST), states, and bins
       TEST:
         enabled: True
         states:
           - label: unbound
             coords: [[8.0]]
           - label: bound
             coords: [[3.99]]
         bins:
           - type: RectilinearBinMapper
             boundaries: [[0.0,4.0,8.00,100000]]
</pre>

The table below describes the various keyword options.  

| Option           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `directory`        | Specifies the directory where analysis files are stored                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `analysis_schemes` | Under this subheading, one or more "analysis schemes" may be specified; each analysis scheme comprises a set of analysis parameters. Using multiple analysis schemes is a convenient way to test out the effect of different parameters on your results.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `bins`             | Here we specify binning parameters for analysis of the simulation, which may be the same or different from binning parameters used during the course of the weighted ensemble simulation. Both the type of bin mapper and bin boundaries should be specified.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `states`           | Here we specify states, which are defined as collections of one or more bins. During the analysis, rate constants and fluxes will be calculated from each state to every other state. Often times, you may want the states to correspond to a physically meaningful partition of the state space, such as bound and unbound states. Each state should have a label. Boundaries of the state are specified using a list of coordinates; each of these coordinates is assigned to a bin, as defined in the `bins` section of the yaml file under `analysis_schemes`. Each bin to which a coordinate is assigned is then a member of the state being defined. For example, `- [0,1]` would specify that all bins including progress coordinates 0 or 1 would be included in the corresponding state. |
| `kinetics`         | Options specific to analyzing the kinetics                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `step_iter`        | When analyzing and averaging kinetic data, skip ahead in blocks of the specified number of WE iterations.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `evolution`        | Specify how to average kinetic data. Here, we cumulatively average.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |


Parameters may be specified globally or for each analysis scheme individually.  In the example at hand, the options under the keyword `kinetics` are applied to every analysis scheme (though here we only have one analysis scheme).  Alternatively, the same options could be specified under each analysis scheme.

Execute `w_jupyter` on the commandline to launch a Jupyter Notebook instance, from which one can open `analysis.ipynb` and interactively execute each section of the analysis by typing Shift-Enter within each cell. One of the cells, for example, plots the progress coordinate of the heaviest walker per time point:

[[_static/odld_hw.png]]

Although the `odld/` and `odld_exe/` examples represent WESTPA prototypes, much value can be gleaned from direct comparison of the differences in the setup of the simulation structures.




