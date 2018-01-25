[Under construction...]

by Upendra Adhikari and Barmak Mostofian
<br />
<br />
**Overview**<br />
In this tutorial, we use WESTPA to simulate the folding and unfolding of the small peptide chignolin and to calculate the corresponding rates.  The problem of protein folding has received considerable attention in molecular biology and the molecular dynamics (MD) simulation of this process is very challenging due to the relatively long time scales involved.  This challenge can be tackled with the weighted ensemble technique.
  
The decapeptide chignolin (sequence: GYDPETGTWG) forms a beta-hairpin structure.  Thus, it represents a very common protein structural motif and it is small enough to repeatedly fold and unfold during ordinary 'brute force' MD simulations, which provide a reference data set for comparison with WESTPA results.  We are interested in comparing the folding/unfolding dynamics of chignolin estimated via WESTPA to data from brute-force simulation methods, demonstrating the correctness and potential usefulness of the weighted ensemble approach.  (Note that WESTPA is not needed for chignolin, since it exhibits sufficiently fast dynamics for good sampling by regular MD.  In fact, WESTPA requires more computational resources than brute-force MD for this simple system, although that is not representative for more complex systems.)  A key goal of this tutorial is to learn how to use the WESTPA flux analysis tools for the calculation of the rate of an event.

This tutorial assumes that the user has some basic knowledge of the AMBER simulation suite and has studied the WESTPA introductory tutorial.  In the following, we discuss the chignolin simulation files and the parameters set to perform brute-force and  WESTPA simulations of chignolin folding and unfolding.  Finally, we describe how to run the simulations and how to derive and interpret the rates of the simulated process.  We would like to note up front that significantly more computing time is required for converged folding simulations and hence we suggest the user should start with the unfolding simulations.<br /><br />    

**Required Files**<br />
All required input files can be retrieved from _here_.<br/>
These are two directories, _chignolin_folding_ and _chignolin_unfolding_, which contain the necessary files for for the folding and unfolding WESTPA simulations, respectively.
<br />

The following files are AMBER-specific:

File | Description 
----- | ----------
reference.pdb | coordinates of the chignolin starting structure	
chignolin.rst7 |	restart file of the chignolin starting structure
chignolin.prmtop	 | parameter and topology file of chignolin
md-genvel.in | initial MD simulation config file, which is being used in the first WESTPA iteration (velocities are generated); all parameters are explained as comments in the file
md-continue.in | initial MD simulation config file, which is being used in the first WESTPA iteration (velocities are generated); all parameters are explained as comments in the file
ptraj_rmsd_init.in | analysis script for the RMSD calculation of the starting chignolin conformation with itself
ptraj_rmsd.in | analysis script for the RMSD calculation of chignolin after each WESTPA segment simulation with respect to the starting structure 
<br />


The following files are WESTPA-specific:

File | Description 
----- | ----------
west.cfg	 | configuration file
system.py | driver file
env.sh | environment setting file
init.sh	| simulation initiation file
get_pcoord.sh | obtaining the starting conformation progress coordinate
run.sh | simulation run file (making use of the zmq work manager to distribute calculations over all available processors)
runseg.sh | running segment simulations and obtaining its progress coordinate
run.qsub | WESTPA simulation submission script (needs to be adjusted to the user's job scheduling system) |

<br /><br />
**System Details**<br />
A beta-hairpin chignolin structure, retrieved from the Protein Data Bank (ID: 1UAO), serves as the starting structure for the brute-force and for the WESTPA unfolding simulations (the starting structure for the WESTPA folding simulations can be selected from the brute-force simulation).  The parameters were derived from the recently optimized AMBER force field ff14SBonlysc.  The simulations are performed with the Generalized Born implicit solvent model at T = 275 K.  All simulations and analysis are done with the AMBER programs pmemd and ptraj.

<br /><br />
**Selection of WESTPA Parameters**<br />
An adequate parameter for our illustration with the chignolin peptide is the root mean-square deviation (RMSD) of Cα atom coordinates with respect to those of the starting structure, which will be the progress coordinate for WESTPA.  Although the RMSD with respect to a single reference structure is generally not an ideal coordinate for describing states, it is sufficient for our example.  The progress coordinate bin width is 0.2 Å and 4 simulation trajectories are started in every bin at every iteration.  The WESTPA simulation spans 2000 iterations and every iteration segment simulation is τ = 20 ps long.  Folded and unfolded states are defined based on maximum and minimum RMSD values, respectively, which are indicated below.  The state definitions are designed to avoid potential recrossing artifacts in rate calculations, which is the primary goal.

<br /><br />
**Brute-Force Simulations**<br />
The user can run the brute-force simulation and compute the chignolin RMSD with the following commands:<br />
_qsub run-bf.qsub_<br />
_ptraj ptraj_rmsd_bf.in_<br />
(The submission script might have to be adjusted.)

Figure 1 shows the RMSD over simulation time for the brute-force simulation starting with the folded beta-hairpin.  This informs us that several unfolding and re-folding events take place within 2000 ns and that the peptide can assume RMSD values >4 Å when unfolding and <0.5 Å upon re-folding.  As indicated in Figure 1, we choose these threshold values to define folded and unfolded structures, respectively (and this pair of values is also used to define target states in WESTPA simulations, as mentioned above).  The rate of unfolding can be derived from this simulation simply by tracking the unfolding events during the given simulation time.  More specifically we quantify the rate as the inverse of the mean first-passage time (MFPT), where the FPT for unfolding is the time required to reach the unfolded threshold (RMSD > 4 Å) after first folding, i.e. reaching RMSD < 0.5 Å.  The opposite holds for the derivation of folding rates.  The rate of unfolding is estimated to be 0.87 x 108 s-1 (confidence interval: 0.67 x 108 s-1 - 1.21 x 108 s-1) and the rate of folding is estimated to be 1.4 x 107 s-1 (confidence interval: 0.87 x 107 s-1 - 3.98 x 107 s-1).   




   


