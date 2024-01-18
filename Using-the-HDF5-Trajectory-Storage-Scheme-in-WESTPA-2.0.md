## Using the HDF5 Trajectory Storage Scheme in WESTPA 2.0

In order to use the new HDF5 trajectory storage framework that was added in WESTPA 2.0, you will need to change a few files from the normal WESTPA setup. A working example is provided in the [WESTPA 2.0 basic Na+/Cl- association tutorials](https://github.com/westpa/westpa2_tutorials/tree/main/tutorial7.5-hdf5).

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