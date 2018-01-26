[Under construction...]

by Upendra Adhikari and Barmak Mostofian
<br />
<br />
**Overview**<br />
In this tutorial, we use WESTPA to simulate the folding and unfolding of the small peptide chignolin and to calculate the corresponding rates.  The problem of protein folding has received considerable attention in molecular biology and the molecular dynamics (MD) simulation of this process is very challenging due to the relatively long time scales involved.  This challenge can be tackled with the weighted ensemble technique.
  
The decapeptide chignolin (sequence: GYDPETGTWG) forms a beta-hairpin structure.  Thus, it represents a very common protein structural motif and it is small enough to repeatedly fold and unfold during ordinary 'brute force' MD simulations, which provide a reference data set for comparison with WESTPA results.  We are interested in comparing the folding/unfolding dynamics of chignolin estimated via WESTPA to data from brute-force simulation methods, demonstrating the correctness and potential usefulness of the weighted ensemble approach.  (Note that WESTPA is not needed for chignolin, since it exhibits sufficiently fast dynamics for good sampling by regular MD.  In fact, WESTPA requires more computational resources than brute-force MD for this simple system, although that is not representative for more complex systems.)  A key goal of this tutorial is to learn how to use the WESTPA flux analysis tools for the calculation of the rate of an event.

This tutorial assumes that the user has some basic knowledge of the AMBER simulation suite and has studied the WESTPA introductory tutorial.  In the following, we discuss the chignolin simulation files and the parameters set to perform brute-force and  WESTPA simulations of chignolin folding and unfolding.  Finally, we describe how to run the simulations and how to derive and interpret the rates of the simulated process.  We would like to note up front that significantly more computing time is required for converged folding simulations and hence we suggest the user should start with the unfolding simulations.<br /><br />    

**Required Files**<br />
All required input files can be retrieved from [**_here_**](_static/chignolin_files.tar).<br/>
These are three directories, _WE_folding_, _WE_unfolding_, and _bruteforce_, which contain the necessary files for the corresponding simulations.
<br />

The following files are AMBER-specific:

File | Description 
----- | ----------
reference.pdb | coordinates of the chignolin starting structure	
chignolin.rst7 |	restart file of the chignolin starting structure
chignolin.prmtop	 | parameter and topology file of chignolin
md-genvel.in | initial MD simulation config file, which is being used in the first WESTPA iteration (velocities are generated)
md-continue.in | MD simulation config file, which is being used in continuing WESTPA iterations (velocities are taken from parent restart files)
md-bruteforce.in | MD simulation config file for a longer brute-force simulation
ptraj_rmsd_init.in | analysis script for the RMSD calculation of the starting chignolin conformation with itself
ptraj_rmsd.in | analysis script for the RMSD calculation of chignolin after each WESTPA segment simulation with respect to the starting structure 
ptraj_rmsd_bf.in | analysis script for the RMSD of chignolin with its starting structure during the brute-force simulation 
run_bf.qsub | brute-force AMBER simulation submission script (needs to be adjusted to the user's job scheduling system)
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

<br /><br />
![Figure 1](_static/chignolin_fig1.png) <br />
Figure1: RMSD vs simulation time for the brute force simulation of chignolin.

<br /><br />
**WESTPA Simulations**<br />
The user can run the WESTPA simulations with the following commands:<br />
_./init.sh_<br />
_qsub run-we.qsub_<br />
(The submission script might have to be adjusted.)

The mean flux (probability per unit time reaching the target state) is the rate of interest here - [it is exactly the inverse MFPT](http://statisticalbiophysicsblog.org/?p=8).  The user can run the WESTPA analysis tool to extract this value in the following way:<br />
_$WEST_ROOT/bin/w_fluxanl --evol_<br />
_python mean_rate.py 20e-12_<br />
The first command yields the file fluxanl.h5, which contains the probability flux reaching the unfolded target state averaged up to the given simulation time.  Running the script mean_rate.py converts this to a rate (the inverse of the flux).  The given command-line argument (20e-12) is the WESTPA segment simulation length (τ) in seconds.  In order to reduce the impact of the initial unfolding events, we want to average the rate at any time over the previous 50% of iterations, e.g. the average rate at molecular times of 5-10 ns to be shown at 10 ns.  The user can get this rate with the following commands:<br />
_$WEST_ROOT/bin/w_fluxanl_<br />
_python mean50_rate.py  20e-12_<br />
This time, fluxanl.h5 contains the instantaneous flux at any iteration and the script mean50_rate.py converts the average over the last 50% of iterations to a rate.

The weights used in WESTPA enable estimation of the exact rate, which should match that obtained from averaging FPTs obtained from brute force.  One subtle difference is that the WESTPA calculation estimates the MFPT based on the chosen initial structure(s) which may not correspond precisely to the ensemble of starting structures implicit in extracting first-passage events from a long MD run.

Figure 2 shows the evolution of the chignolin unfolding rate as a function of molecular simulation time during a WESTPA run.  Independent runs converge after ~20 ns at an unfolding rate (0.6 - 0.8 x108 s-1) comparable to that derived from brute force simulations.  The above-mentioned difference in rate calculation between the brute force and the WESTPA simulations may be responsible for the slightly different results obtained: note that a 1.5-fold difference in rate constants amounts to only ~0.22 kcal/mol difference in the effective free energy barrier to unfolding.

<br /><br />
![Figure 2](_static/chignolin_fig2.png) <br />
Figure 2: Estimating the unfolding rate of chignolin.  The average unfolding rate of the previous 50% of the given molecular time is shown in a semi-logarithmic plot for three independent WESTPA simulations (black, red, and green profiles) with the same folded starting structure (see lower left).  The corresponding rate from the brute force simulation is indicated by the horizontal blue line and its confidence interval by the shaded region.  The molecular time corresponds to the simulation time of a continuous trace of simulation segments and is different from the total aggregate time of all simulation segments, ~1300 ns on average for each simulation.

<br /><br />
Figure 3 shows similar results obtained from independent WESTPA folding simulations started from the same unfolded structure.  Interestingly, although the folding rate (0.3 - 0.8 x 107 s-1) is of the same order as the unfolding rate, significantly longer simulation times (>10 times in aggregate time per independent WESTPA simulation) were required to reach converged folding rates compared to the unfolding rates (see Figure 2).  This indicates the more complicated nature of the folding relative to the unfolding process.  During the beta-hairpin folding distinct hydrogen bonds must be formed between the neighboring anti-parallel strands, and possibly in a specific order, so that the peptide assumes an RMSD value of <0.5 Å.  Unfolding, in contrast, does not have to be achieved in a systematic way, probably by simultaneous hydrogen bond breaking, in order to reach RMSD > 4 Å.  This difference is captured by the faster convergence of unfolding rates than those of the folding process.

<br /><br />
![Figure 3](_static/chignolin_fig3.png) <br />
Figure 3: Estimating the folding rate of chignolin.  The average unfolding rate of the previous 50% of the given molecular time is shown in a semi-logarithmic plot for three independent WESTPA simulations (black, red, and green profiles) with the same unfolded starting structure (see lower left).  Note the significantly longer molecular and aggregate simulation times for each simulation to obtain converged rates of folding compared to unfolding (see Figure 2).  The corresponding rate from the brute-force simulation is indicated by the horizontal blue line and its confidence interval by the shaded region.       

