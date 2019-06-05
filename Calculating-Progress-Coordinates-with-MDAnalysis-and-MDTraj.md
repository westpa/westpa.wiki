by Page Harrison and Max Dudek

## Overview ## 

In this tutorial we will use either the MDAnalysis and MDTraj analysis suites to calculate the progress coordinate for WESTPA simulations sampling p53 peptide conformation in explicit solvent. We will use the C-alpha RMSD of the p53 peptide from its MDM2-bound conformation as our progress coordinate. A prerequisite to this tutorial is the completion of one of the introductory [[WESTPA Tutorials]] involving the Na+/Cl- system.

You will also need to install either the MDAnalysis or MDTraj analysis package. The MDAnalysis package can be found [here](https://www.mdanalysis.org/pages/installation_quick_start), and the MDTraj package can be found [here](http://mdtraj.org/1.9.0/installation.html).

Below, you can download the required input files for:
* [MDAnalysis](https://github.com/westpa/westpa_tutorials/tree/master/pcoord_mdanalysis)
* [MDTraj
](https://github.com/westpa/westpa_tutorials/tree/master/pcoord_mdtraj)
### Explanation of Files and Scripts ### 

The master configuration file for the simulation, <code>west.cfg</code> specifies the dimension of the progress coordinate (pcoord_ndim), as well as how many progress coordinate data points should be returned from each segment (pcoord_len). (It specifies many other things but these are of primary interest for this tutorial as they specify the shape of the progress coordinate.)

The script <code>rmsd.py</code> is responsible for using MDTraj or MDAnalysis to calculate the RMSD values during the simulation. Read the comments in the script to understand its setup for each package (there is a unique version for both).

Two scripts are responsible for calling <code>rmsd.py</code> at different points in the simulation (both found in <code>westpa_scripts/</code>):
* <code>get_pcoord.sh</code> calculates the progress coordinate during the initialization of the system. Because dynamics have not been run yet, WESTPA only needs a single point progress coordinate, rather than an array. This difference is controlled by the <code>FORM</code> argument, explained in the <code>rmsd.py</code> script.
* <code>runseg.sh</code> calculates the progress coordinate during molecular dynamics. It passes each segment's trajectory file as input to the custom progress coordinate loader, <code>rmsd.py</code>.

There are slight differences in these files for the MDAnalysis and MDTraj setups, explained in the comments of each script.

#### Files in amber_config Directory ####
* <code>P53.MDM2.prmtop</code> - The topology file.
* <code>md.in</code> - The input file which describes conditions for the molecular dynamics simulations.

The other files needed for the simulation are found in the bstates folder, and are explained in the MDAnalysis/MDTraj specific sections.

### Running the Simulation ###

Before running the simulation, you may want to change the binning scheme, the number of iterations, or other simulation parameters, which can be found in <code>west.cfg</code>.

To run the simulation, only two scripts must be executed:
<code>init.sh</code> - initialize the system
<code>run.sh</code> - begin the molecular dynamics simulations

To initialize the system:
<pre>./init.sh</pre>

To run the simulation in the background:
<pre>./run.sh &</pre>

To monitor the progress of the simulation, a tail can be called to west.log:
<pre>tail -f west.log</pre>

The rest of the tutorial is specific to the software package used. See below for info on MDAnalysis and MDTraj.

## MDAnalysis ##

### Files in bstates Directory ###
* <code>P53.MDM2.rst</code> - Used as initial crystal structure to compare to the trajectory when calculating the RMSD and to start new trajectories in <code>runseg.sh</code>.
* <code>bstates.txt</code> - specify restart file <code>P53.rst</code>.

## MDTraj ##

### Files in bstates Directory ###
* <code>P53.MDM2.nc</code> -  because MDTraj does not support restart files, this file is used in <code>get_pcoord.sh</code> to calculate the initial progress coordinate. It is also used by <code>runseg.sh</code> as an initial crystal structure to compare to the trajectory when calculating the RMSD.
* <code>P53.MDM2.rst</code> - Used to start new trajectories in <code>runseg.sh</code>.
* <code>bstates.txt</code> - specify restart file <code>P53.MDM2.rst</code>.

