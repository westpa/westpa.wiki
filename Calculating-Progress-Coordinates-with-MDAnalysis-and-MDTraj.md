by Page Harrison and Max Dudek

## Overview ## 

In this tutorial we will use either the MDAnalysis and MDTraj analysis suites to calculate the progress coordinate for WESTPA simulations involving the conformational sampling of the p53 peptide in generalized Born implicit solvent. The progress coordinate that we will be using is the C-alpha RMSD of the p53 peptide from its MDM2-bound conformation. A prerequisite to this tutorial is the completion of an introductory [[WESTPA Tutorials]] involving the Na+/Cl- system.

You will also need to install either the MDAnalysis or MDTraj analysis package. The MDAnalysis package can be found [here] (https://www.mdanalysis.org/pages/installation_quick_start), and the MDTraj package can be found [http://mdtraj.org/1.9.0/installation.html here].

Below, you can download the required input files for:
* MDAnalysis
* MDTraj

### Explanation of Files and Scripts ### 

The script <code>pcoord_loader.py</code> is responsible for using MDTraj or MDAnalysis to calculate the RMSD values during the simulation.

Two scripts are responsible for calling <code>pcoord_loader.py</code> at different points in the simulation (both found in <code>westpa_scripts/</code>:
<code>get_pcoord.sh</code> calculates the initial progress coordinate during the initialization of the system. Because dynamics have not been run yet, WESTPA only needs a single point progress coordinate, rather than an array. This difference is controlled by the <code>single_point</code> argument, explained in the <code>pcoord_loader</code> script.
<code>runseg.sh</code> calculates the progress coordinate during molecular dynamics. In this case, <code>single_point = False</code>. 

<code>runseg.sh</code>has been changed to return the trajectory file to the location <code>$WEST_PCOORD_RETURN</code>. This trajectory file is then given as input to the custom progress coordinate loader, <code>pcoord_loader.py</code>.

<code>west.cfg</code> specifies the custom progress coordinate loader, <code>pcoord_loader.py</code>, which calculates the RMSD of the trajectory in <code>$WEST_PCOORD_RETURN</code>.

#### Files in amber_config Directory ####
* <code>P53.prmtop</code> - the topology file
* <code>md.in</code> - the input file which describes conditions for the molecular dynamics simulations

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
 <code>P53.rst</code> - used to start new trajectories in runsegs.sh
 <code>P53.ncdf</code> - used by <code>pcoord_loader.py</code> as initial crystal structure of P53.
<code>bstates.txt</code> - specify restart file <code>P53.rst</code>

### pcoord_loader.py ###

Note: You will have to edit this file to change the path names in the python scripts from <code>/simulation_directory_path/</code> to your path to the tutorial directory. 

```python
import MDAnalysis as mda
from MDAnalysis.analysis.rms import RMSD
import numpy
import westpa

def load_pcoord(fieldname, pcoord_return_filename, segment, single_point = False):
    # fieldname = 'pcoord' for this function, as it's the pcoord.
    # pcoord_return_filename = a string containing the filename of whatever is piped 
    # into $WEST_PCOORD_RETURN
    # segment = the segment object itself. We'll be replacing
    # segment.pcoord with whatever we calculate here.
    # single_point = whether we're evaluating a basis/initial state or not.
    # During dynamics, it's false, which means our pcoord should be a numpy array
    # shaped as ndim/pcoord_length, as defined in west.cfg.
    # Otherwise, it's a numpy array with shape = ndim.
    
    system = westpa.rc.get_system_driver() 
    assert fieldname == 'pcoord'

    if single_point:
        form = "RESTRT"
    else:
        form = "NCDF"

    # Create Universe objects for initial structure and segment structure. (args: topology file, trajectory file)
    # If segment file is Amber netCDF trajectory, it must have extension ".ncdf" to be recognized
    # automatically by MDAnalysis. The filetype can also be specified using the optional "format" argument.
    init_u = mda.Universe("/simulation_directory_path/P53/amber_config/P53.prmtop",
                          "/your_directory_path/P53/bstates/P53.ncdf")
    seg_u = mda.Universe("/simulation_directory_path/P53/amber_config/P53.prmtop", pcoord_return_filename,
                          format=form)
    
    # Create c-alpha AtomGroups.
    init_cAlpha = init_u.select_atoms("name CA")
    seg_cAlpha = seg_u.select_atoms("name CA") 
   
    # Calculate RMSD (relative to initial structure) at each time step, write data to file specified in argument
    # filename.
    R = RMSD(seg_cAlpha, init_cAlpha, select = 'name CA')
    R.run()
    R.save()
    
    pcoord = R.rmsd[:,2]

    if single_point:
        expected_shape = (system.pcoord_ndim,)
        if pcoord.ndim == 0:
            pcoord.shape = (1,)
    else:
        expected_shape = (system.pcoord_len, system.pcoord_ndim)
        pcoord.shape = (len(pcoord),1)
    if pcoord.shape != expected_shape:
        raise ValueError('progress coordinate data has incorrect shape {!r} [expected {!r}]'.format(pcoord.shape,
                          expected_shape))
   
    segment.pcoord = pcoord 

```
## MDTraj ##

### Files in bstates Directory ###
* <code>P53.rst</code> - used to start new trajectories in <code>runsegs.sh</code>
* <code>P53.nc</code> - because MDTraj does not support restart files, this file used in <code>get_pcoord.sh</code> to calculate the initial progress coordinate. It is also used by <code>pcoord_loader.py</code> as an initial crystal structure to compare to the trajectory when calculating the RMSD.
* <code>bstates.txt</code> sets the variable <code>$WEST_PARENT_DATA_REF</code> to <code>“P53”</code>, allowing both  <code>P53.rst</code> and <code>P53.nc</code> to be referenced in their respective scripts by appending the appropriate extension.


### pcoord_loader.py ###

```python
import mdtraj as md
import numpy, westpa

def pcoord_loader(fieldname, pcoord_return_filename, segment, single_point=False):
    # fieldname: should always be 'pcoord' for this function, as it's the pcoord.

    # pcoord_return_filename: a string containing the filename of whatever is copied/piped
    # into $WEST_PCOORD_RETURN. In this case, it will be a trajectory file
    # which we are calculating the RMSD of.

    # segment: the segment object itself.  We'll be replacing
    # segment.pcoord with the progress coordinate (RMSD) we calculate here.

    # single_point: whether we're evaluating a basis/initial state or not.
    # During dynamics, it's false, which means our pcoord should be a numpy array
    # shaped as ndim/pcoord_length, as defined in west.cfg
    # Otherwise, it's a numpy array with shape = ndim.

    # Lets us reference variables from WESTPA
    system = westpa.rc.get_system_driver()

    # Make sure that the fieldname argument is 'pcoord'
    assert fieldname == 'pcoord'

    # Locate the topology file
    topFile = 'amber_config/P53.prmtop'

    # Load the reference crystal
    # The .load() function automatically recognizes the given file as a netcdf file
    # from the .nc extension
    crystal = md.load('bstates/P53.nc', top=topFile)

    # Load the trajectory
    # Here the .load_netcdf() function is used because the pcoord_return_filename file
    # does not have an extension, so we need to let MDTraj know that it is a netcdf file.
    traj = md.load_netcdf(pcoord_return_filename, top=topFile)

    # Calculate the rmsd of the trajectory relative to the crystal.
    # The .rmsd() function takes an optional third int argument which refers to
    # the frame in the reference to measure distances to. By default, the frame
    # is set to 0. A general form of the function is:
    # MDTraj.rmsd(target, reference, frame=0) which returns a numpy array
    rmsd = md.rmsd(traj,crystal)

    # Below we check to make sure the shape of the array is what WESTPA expects.
    # Here system.pcoord_ndim refers to the number of dimensions in the
    # progress coordinate, which in this case is 1.
    # system.pcoord_len refers to the number of times the trajectory coordinates
    # are saved during each iteration (100 in this case)

    # The check is different if we are checking a single point during initialization.
    # If single_point = True, then we only need the last value in the array.
    if single_point:
        rmsd = numpy.array(rmsd[-1]) # Get the last value in the array
        expected_shape = (system.pcoord_ndim,) # Expects a 1x1 array
        #Correct the shape if needed
        if rmsd.ndim == 0:
            rmsd.shape = (1,)

    # During dynamics, WESTPA expects a 2D array, with size (pcoord_len, pcoord_ndim)
    else:
        expected_shape = (system.pcoord_len, system.pcoord_ndim) # Expects a 100x1 array
        if rmsd.ndim == 1:
            rmsd.shape = (len(rmsd),1)

    # Send a debug message if the shape is different from what is expected
    if rmsd.shape != expected_shape:
        raise ValueError('progress coordinate data has incorrect shape {!r} [expected {!r}]'.format(rmsd.shape,
                                                                                                    expected_shape))

    # Send the calculated rmsd array to the segment object
    segment.pcoord = rmsd

```