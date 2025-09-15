## Using the HDF5 Trajectory Storage Scheme in WESTPA 2.0 (v2022.XX)

In order to use the new HDF5 trajectory storage framework that was added in WESTPA 2.0, you will need to change a few files from the normal WESTPA setup. A working example is provided in the [WESTPA 2.0 basic Na+/Cl- association tutorials](https://github.com/westpa/westpa2_tutorials/tree/main/tutorial7.5-hdf5). By default, WESTPA uses ``MDTraj`` as the default loader to load and save MD trajectories into the per-iter HDF5 file.

- In your `west.cfg`, make sure that your `west.data.data_ref.iteration`  is pointing to an iteration h5 file. An example is shown below:
```
    data:
      west_data_file: west.h5
      datasets:
        - name:        pcoord
        scaleoffset: 4
      data_refs:
        iteration:     $WEST_SIM_ROOT/traj_segs/iter_{n_iter:06d}.h5
        segment:       $WEST_SIM_ROOT/traj_segs/{segment.n_iter:06d}/{segment.seg_id:06d}
        basis_state:   $WEST_SIM_ROOT/sbstates/{basis_state.auxref}
        initial_state: $WEST_SIM_ROOT/istates/{initial_state.iter_created}/{initial_state.state_id}.xml
```

- In your `get_pcoord.sh` file, add the following to the end, changing the names of files to match what topology/coordinate files you are using in your system:
```
cp $WEST_SIM_ROOT/common_files/bstate.pdb $WEST_TRAJECTORY_RETURN # The system topology
cp $WEST_STRUCT_DATA_REF/basis.xml $WEST_TRAJECTORY_RETURN # The coordinates of your bstate

cp $WEST_SIM_ROOT/common_files/bstate.pdb $WEST_RESTART_RETURN # The system topology
cp $WEST_STRUCT_DATA_REF/basis.xml $WEST_RESTART_RETURN/parent.xml # The coordinates of your bstate file
```

- In your `runseg.sh`, add the following to the end, again, make sure to change file names as neccessary:
```
cp bstate.pdb $WEST_TRAJECTORY_RETURN # The system topology
cp seg.dcd $WEST_TRAJECTORY_RETURN # The resulting segment trajectory file

cp bstate.pdb $WEST_RESTART_RETURN # The system topology
cp seg.xml $WEST_RESTART_RETURN/parent.xml # The resulting segment restart file

cp seg.log $WEST_LOG_RETURN
```

- If you don't want to keep the individual trajectory files (which are saved in addition to the h5 trajectories), you can add the following to your `post_iter.sh` file to clean up after every iteration. For example, there could be multiple repeated trajectories saved for different post-analysis purposes. Make sure that the iteration h5 files are being saved off properly before doing this!
```
ITER=$(printf "%06d" $WEST_CURRENT_ITER)
rm -rf traj_segs/$ITER
```

**Very Important!** If you are running dynamics with Amber, make sure that _all_ of your restart files have the `.ncrst` file extension, as `mdtraj` will only recognize that one and not, for example `.rst`.


## Distributing HDF5 Framework coordinate extraction to workers

When using the default `mdtraj_trajectory_loader`, the main process serially loads in each topology and trajectory pair from each segment and save it into the per-iter H5 file. When the system is especially large (~1M+ atoms), this can create a significant bottleneck in the WE simulation. To speed this up, users (with WESTPA v.2022.13+, not released as of 2025-09-15) can use the HDF5 Framework in a way that coordinate extraction is offloaded to the workers or be done by MDAnalysis. Topology loading/writing in every iteration could also be bypassed by copying a template file with only the topology to speed up trajectory saving into the per-iter H5 File. (Except for the first time needed to create that template, either in `w_init` or `w_run`). The latter option is automated.

Previous behavior (mdtraj) is retained as a fallback. Users may use `mdtraj` or `mdanalysis` or netcdf4 (for AMBER .nc files) for the coordinate extraction step, which could also be done manually in `runseg.sh`. Please follow the example in the following repo:
https://github.com/jeremyleung521/westpa-test-systems/tree/hdf5-amber-test/test-hdf5-amber

### Changes in the sample directory

#### Letting WESTPA workers extract coordinates from trajectories
Users may also use `MDAnalysis`, `netCDF4` for all the trajectory loading by setting the following in `west.cfg`. Users should expect the same behavior and would pass the same files to `$WEST_TRAJECTORY_RETURN` as before.
```
west:
  executable:
    datasets:
      - name:   trajectory
        loader:  mda_trajectory_loader
```

loader OPTIONS:
```
loader: mda_trajectory_loader  # use MDAnalysis
loader: mdtraj_trajectory_loader  # use MDTraj, default, same as previous behavior
loader: netcdf_trajectory_loader  # use NetCDF4 to load trajectories. # for Amber .nc trajectories only
loader: npy_data_reader  # extract coordinates manually. Pass a .npy file to $WEST_TRAJECTORY_RETURN instead.
```

#### Extracting coordinates from trajectories manually
- `get_coords.py`, script for extracting coordinates
```
from netCDF4 import Dataset
import numpy
rootgrp = Dataset('parent.ncrst', 'r', format="NETCDF3")
rootgrp2 = Dataset('seg.nc', 'r', format="NETCDF3")

coords = numpy.concatenate(([rootgrp.variables['coordinates'][:]], rootgrp2.variables['coordinates'][:]))

numpy.save('coords.npy', coords)
```

- In `runseg.sh`, extract and pass coordinates (in a npy pickle file) to `$WEST_TRAJECTORY_RETURN`
```
ln -sv $WEST_SIM_ROOT/common_files/get_coords.py
# Scrape coords and output into npy file.
python get_coords.py
cat coords.npy > $WEST_TRAJECTORY_RETURN
```

- Set trajectory to use `npy_data_loader`
```
west:
  executable:
    dataset:
      - name:    trajectory
        loader:   npy_data_loader
```