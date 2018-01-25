[Under construction...]


by Upendra Adhikari and Barmak Mostofian

**Overview:**
In this tutorial, we use WESTPA to simulate the folding and unfolding of the small peptide chignolin and to calculate the corresponding rates.  The problem of protein folding has received considerable attention in molecular biology and the molecular dynamics (MD) simulation of this process is very challenging due to the relatively long time scales involved.  This challenge can be tackled with the weighted ensemble technique.
  
The decapeptide chignolin (sequence: GYDPETGTWG) forms a beta-hairpin structure.  Thus, it represents a very common protein structural motif and it is small enough to repeatedly fold and unfold during ordinary 'brute force' MD simulations, which provide a reference data set for comparison with WESTPA results.  We are interested in comparing the folding/unfolding dynamics of chignolin estimated via WESTPA to data from brute-force simulation methods, demonstrating the correctness and potential usefulness of the weighted ensemble approach.  (Note that WESTPA is not needed for chignolin, since it exhibits sufficiently fast dynamics for good sampling by regular MD.  In fact, WESTPA requires more computational resources than brute-force MD for this simple system, although that is not representative for more complex systems.)  A key goal of this tutorial is to learn how to use the WESTPA flux analysis tools for the calculation of the rate of an event.

This tutorial assumes that the user has some basic knowledge of the AMBER simulation suite and has studied the WESTPA introductory tutorial.  In the following, we discuss the chignolin simulation files and the parameters set to perform brute-force and  WESTPA simulations of chignolin folding and unfolding.  Finally, we describe how to run the simulations and how to derive and interpret the rates of the simulated process.  We would like to note up front that significantly more computing time is required for converged folding simulations and hence we suggest the user should start with the unfolding simulations.    

