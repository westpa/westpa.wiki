By Nick Rego

<tt>w_assign</tt> uses simulation output to assign walkers to user-specified bins and macrostates.  These assignments are required for some other simulation tools, namely w_kinetics and w_kinavg.

<tt>w_assign</tt> supports parallelization (see [[UserGuide:ToolRefs#Work_Manager_Options|general work manager options]] for more on command line options to specify a work manager).

== Overview ==

Usage:
 w_assign [-h] [-r RCFILE] [--quiet | --verbose | --debug] [--version]
                [-W WEST_H5FILE] [-o OUTPUT]
                [--bins-from-system | --bins-from-expr BINS_FROM_EXPR | --bins-from-function BINS_FROM_FUNCTION]
                [-p MODULE.FUNCTION]
                [--states STATEDEF [STATEDEF ...] | --states-from-file STATEFILE | --states-from-function STATEFUNC]
                [--wm-work-manager WORK_MANAGER] [--wm-n-workers N_WORKERS]
                [--wm-zmq-mode MODE] [--wm-zmq-info INFO_FILE]
                [--wm-zmq-task-endpoint TASK_ENDPOINT]
                [--wm-zmq-result-endpoint RESULT_ENDPOINT]
                [--wm-zmq-announce-endpoint ANNOUNCE_ENDPOINT]
                [--wm-zmq-listen-endpoint ANNOUNCE_ENDPOINT]
                [--wm-zmq-heartbeat-interval INTERVAL]
                [--wm-zmq-task-timeout TIMEOUT]
                [--wm-zmq-client-comm-mode MODE]

== Command-Line Options ==

See the [[UserGuide:ToolRefs|general command-line tool reference]] for more information on the general options.

== Input/output Options ==

  -W, --west-data file
  : Read simulation result data from file.  (Default: The hdf5 file specified in the configuration file, 
  by default west.h5)

;<code>'''-o, --output ''outfile''''' </code>
: Write assignment results to file ''outfile''.  ('''Default:''' ''hdf5'' file '''assign.h5''')

== Binning Options ==
Specify how binning is to be assigned to the dataset.

;<code>'''--bins-from-system''' </code>
: Use binning scheme specified by the system driver; system driver can be found in the west configuration file, by default named '''west.cfg''' ('''Default binning''')

;<code>'''--bins-from-expr ''bin_expr'''''</code> 
: Use binning scheme specified in ''<tt>bin_expr</tt>'', which takes the form a Python list of lists, where each inner list corresponds to the binning a given dimension. 
: (for example, "[[0,1,2,4,inf],[-inf,0,inf]]" specifies bin boundaries for two dimensional progress coordinate.  Note that this option accepts the special symbol 'inf' for floating point infinity

;<code>'''--bins-from-function ''bin_func'''''</code>
: Bins specified by calling an external function ''<tt>bin_func</tt>''.  ''<tt>bin_func</tt>'' should be formatted as '[PATH:]module.function', where the function 'function' in module 'module' will be used

== Macrostate Options ==

You can optionally specify how to assign user-defined macrostates.  Note that macrostates must be assigned for subsequent analysis tools, namely <tt>w_kinetics</tt> and <tt>w_kinavg</tt>.

;<code>'''--states ''statedef [statedef ...]''''' </code>
: Specify a macrostate for a single bin as ''<tt>statedef</tt>'', formatted as a coordinate tuple where each coordinate specifies the bin to which it belongs, for instance:
: '[1.0, 2.0]' assigns a macrostate corresponding to the bin that contains the (two-dimensional) progress coordinates 1.0 and 2.0.  Note that a macrostate label can optionally by specified, for instance: 'bound:[1.0, 2.0]' assigns the corresponding bin containing the given coordinates the macrostate named 'bound'.  Note that multiple assignments can be specified with this command, but only one macrostate per bin is possible - if you wish to specify multiple bins in a single macrostate, use the ''<tt>--states-from-file</tt>'' option.

;<code>'''--states-from-file ''statefile'''''</code>
: Read macrostate assignments from ''yaml'' file ''<tt>statefile</tt>''. This option allows you to assign multiple bins to a single macrostate.  The following example shows the contents of ''<tt>statefile</tt>'' that specify two macrostates, bound and unbound, over multiple bins with a two-dimensional progress coordinate:

 ---
 states:
   - label: unbound
     coords:
       - [9.0, 1.0]
       - [9.0, 2.0]
   - label: bound
     coords:
       - [0.1, 0.0]


== Specifying Progress Coordinate ==

By default, progress coordinate information for each iteration is taken from ''pcoord'' dataset in the specified input file (which, by default is ''west.h5'').  Optionally, you can specify a function to construct the progress coordinate for each iteration - this may be useful to consolidate data from several sources or otherwise preprocess the progress coordinate data.

;<code>'''--construct-pcoord ''module.function'', -p ''module.function''''' </code>
: Use the function ''<tt>module.function</tt>'' to construct the progress coordinate for each iteration.  This will be called once per iteration as ''<tt>function(n_iter, iter_group)</tt>'' and should return an array indexable as <tt>[seg_id][timepoint][dimension]</tt>.  The '''default''' function returns the 'pcoord' dataset for that iteration (i.e. the function executes <code>return iter_group['pcoord'][...]</code>)


== Output format ==

The output file (-o/--output, by default "assign.h5") contains the following
attributes datasets:
  ``nbins`` attribute
    *(Integer)* Number of valid bins. Bin assignments range from 0 to
    *nbins*-1, inclusive.
  ``nstates`` attribute
    *(Integer)* Number of valid macrostates (may be zero if no such states are
    specified). Trajectory ensemble assignments range from 0 to *nstates*-1,
    inclusive, when states are defined.
  ``/assignments`` [iteration][segment][timepoint]
    *(Integer)* Per-segment and -timepoint assignments (bin indices).
  ``/npts`` [iteration]
    *(Integer)* Number of timepoints in each iteration.
  ``/nsegs`` [iteration]
    *(Integer)* Number of segments in each iteration.
  ``/labeled_populations`` [iterations][state][bin]
    *(Floating-point)* Per-iteration and -timepoint bin populations, labeled
    by most recently visited macrostate. The last state entry (*nstates-1*)
    corresponds to trajectories initiated outside of a defined macrostate.
  ``/bin_labels`` [bin]
    *(String)* Text labels of bins.
When macrostate assignments are given, the following additional datasets are
present:
  ``/trajlabels`` [iteration][segment][timepoint]
    *(Integer)* Per-segment and -timepoint trajectory labels, indicating the
    macrostate which each trajectory last visited.
  ``/state_labels`` [state]
    *(String)* Labels of states.
  ``/state_map`` [bin]
    *(Integer)* Mapping of bin index to the macrostate containing that bin.
    An entry will contain *nbins+1* if that bin does not fall into a 
    macrostate.
    
Datasets indexed by state and bin contain one more entry than the number of
valid states or bins. For *N* bins, axes indexed by bin are of size *N+1*, and
entry *N* (0-based indexing) corresponds to a walker outside of the defined bin
space (which will cause most mappers to raise an error). More importantly, for
*M* states (including the case *M=0* where no states are specified), axes
indexed by state are of size *M+1* and entry *M* refers to trajectories
initiated in a region not corresponding to a defined macrostate.
Thus, ``labeled_populations[:,:,:].sum(axis=1)[:,:-1]`` gives overall per-bin
populations, for all defined bins and 
``labeled_populations[:,:,:].sum(axis=2)[:,:-1]`` gives overall
per-trajectory-ensemble populations for all defined states. 



= Examples ==