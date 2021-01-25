# Calculating Rate Constants

One awesome feature of weighted ensemble is the ability to directly calculate rate constants from your simulation fluxes into any arbitrary state, including the target state. 

Before calculating rate constants, make sure you consider the following about your simulation:
- [ ] Is your simulation converged? There are ways to monitor convergence that are discussed elsewhere in the wiki, such as plotting the flux into the target state versus time and making sure it has levelled off. Do not calculate rate constants for a simulation that is not yet converged.
- [ ] Are your trajectory weights reasonably large enough? The power of weighted ensemble lies in the splitting of trajectories. This encourages progress towards a target state; however if too much splitting occurred, the resulting trajectory weights may be too small to give accurate rate constants. While the definition of "too small" is not rigid, anything lower then 1E-100 would fit in that category. This may be an indicator that your simulation is not yet converged, but it may be the case that your system is very large or that your timescale is just very long. Please see this page for techniques to make sure that your trajectory weights are not too small.
- [ ] Are my state definitions appropriate? The states you define for analysis do not necessarily have to be the same states you used to run the simulation. Make sure your initial and target states are correctly and accurately defined, as this choice could impact the accuracy of your calculated rate constants. 
- [ ] Do I have high quality reference data to compare my rate constants to? This could include experimental rate constants or rate constants from long brute force simulations. For instructions on calculating rate constants from brute force simulation, see the first section below.
- [ ] What is my concentration? If your system was bi-molecular, you will need to calculate an effective concentration for your system to use in the rate constant calculation. 
- [ ] What was my dynamics timestep?  The tau value is not recorded in the west.h5 file (yet, though this feature may be coming soon so stay tuned...) so you'll have to get it check what it is in your dynamics input files. You should know what it is after having carefully considered this before beginning your simulation, but check and make sure it is correct.

Have you checked all the boxes? Great! Now let's being with the calculations.

## Brute Force Simulations

While this is not necessarily related to WE simulation data, rate constants from brute force simulations can, in the absence of experimental rates, provide a good way to verify your WE rate constants as long as you have run your brute force simulations to convergence. In addition, the basic ideas here for rate constant calculation will also apply in the case of WE simulation data.

One definition of a rate constant is the inverse of the mean first passage time (1/MFPT). Therefore, if you can determine the MFPT of your brute force simulation(s), you will know the rate constant. In a more algorithmic form, the MFPT is equal to the sum of all the individual first passage times observed during the simulation divided by the total number of events. Therefore, to get the MFPT, you will need to:

1. Determine some progress coordinate for your brute force simulation (i.e. distance, RMSD)
2. For every frame in your trajectory, calculate the progress coordinate (using cpptraj or MDAnalysis etc.)
3. For each frame, assign it to a state based off the corresponding progress coordinate value (i.e. x>1 is state 1 and X<1 is state 2)
4. With your list of states, determine how many first passages occurred and what the corresponding times were (in terms of how many frames). The easiest way to do this would be to sum all of the times (total frames) as you loop through any number of brute force simulations and keep track of the counts of transitions from A to B.
5. Calculate the average FPT by dividing the sum of the first passage times by the total number of events.
6. Take the inverse of your MFPT.
7. Now let's fix our units: your MFPT at this point will be in units of inverse frames, since you calculated the passage times above according to the frame counts (you could correct this earlier, but here I correct it at the end). You need to figure out a conversion factor that converts between frames and time to give the rate constant in the correct units. What was the molecular time elapsed for a single frame? It may be the frequency at which your trajectory coordinates were written out, or it may be longer, so check this carefully. For instance, if your trajectory information was written every 10 ps and you assigned states for every frame, your conversion would be 1 frame/1x10-12 seconds.
8. Multiply your MFPT by the conversion factor to get your rate constant in units of time.

That's it! If you had multiple independent brute force simulations, then you can treat all of them as one single simulation with respect to calculating the total number of transitions and the MFPT. You can also then calculate a standard error of the mean and convert to a 95% CI with the appropriate critical value as determined by a t-test with your degrees of freedom.

## Weighted Ensemble Simulations

The following comes from the Hill relation, which says that the probability flux into state B of an A to B transition at steady state is exactly equal to 1/MFPT, where the MFPT is the average of the first passage times observed during the simulation. See this [[blog post|http://statisticalbiophysicsblog.org/?p=8]] for an excellent explanation of the hill relation.

Since WE can give us the probability flux into our target state, the calculation for a rate constant is pretty straightforward. All you'll need to do is convert units from per tau to per second and adjust for concentration if your simulation was of a bi-molecular process. Here are the steps for the most straightforward way of calculating the rate constant from a WE simulation.

1. After your simulation is complete (and converged), define your analysis bins and states in <code>west.cfg</code> and run <code>w_ipa -ao</code>. This will generate an <code>assign.h5</code> file and a <code>direct.h5</code> file. Note, there are quite a few options for the <code>w_ipa</code> program so use the settings in the tutorial as a starting point before changing things on your own. The default settings (as per the tutorial files) will generate evolution datasets, which I will be using for the future steps.
2. Load the <code>direct.h5</code> file into ipython and load it into the <code>h5py</code> module. Extract the cumulatively averaged fluxes from the <code>rate_evolution</code> dataset (this will be the <code>'expected'</code> column) and get the confidence intervals if you ran bootstrapping (by default, bootstrapping is performed every iteration, you can change this to blocked bootstrapping by specifying a block length in <code>west.cfg</code>, please see the tutorials for more details).
3. Divide these rate constants by your tau value in units of seconds. If your simulation was of a unimolecular process, that's it, you have your rate constant evolution over time. If your simulation was of a bimolecular process, divide by the concentration of your system in units of per molar to get your final rate constant values.
4. Plot these rate constants as a function of molecular time and observe the final value of the array for your final rate constant.

This is the simplest way of doing this. You can also cumulatively average from scratch with the fluxes in the <code>total_fluxes</code> and <code>conditional_fluxes</code> dataset, but the values you get should be almost identical.

## Error Estimation

## The RED Scheme

