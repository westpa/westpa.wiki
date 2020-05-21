The command line tools included with the WESTPA software package are broadly separable into two categories:  '''Tools for initializing a simulation''' and '''tools for analyzing results'''.

Command function can be user defined and modified.  The particular parameters of different command line tools are specified, in order of precedence, by:

# User specified command line arguments
# User defined environmental variables
# Package defaults

This page focuses on outlining the general functionality of the command line tools and providing an overview of command line arguments that are shared by multiple tools.  See the Index of Command-Line Tools for a more comprehensive overview of each tool.

All tools are located in the <tt>$WEST_ROOT/bin</tt> directory, where the shell variable '''<tt>WEST_ROOT</tt>''' points to the path where the WESTPA package is located on your machine.

You may wish to set this variable automatically by adding the following to your ~/.bashrc or ~/.profile file:

 export WEST_ROOT="$HOME/westpa"

where the path to the westpa suite is modified accordingly.

== Tools for setting up and running a simulation ==

Use the following commands to initialize, configure, and run a weighted ensemble simulation.  Command line arguments or environmental variables can be set to specify the work managers for running the simulation, where configuration data is read from, and the ''HDF5'' file in which results are stored.  

{| class="wikitable" 
!       Command            !!              Function
|-
| [[man:w_init|<tt>w_init</tt>]]    || Initializes simulation configuration files and environment. Always run this command before starting a new simulation.
|-
| [[man:w_bins|<tt>w_bins</tt>]]    || Set up binning, progress coordinate
|-
| [[man:w_run|<tt>w_run</tt>]]      || Launches a simulation.  Command arguments/environmental variables can be included to specify the work managers and simulation parameters
|-
| [[man:w_truncate|<tt>w_truncate</tt>]]      || Truncates the weighted ensemble simulation from a given iteration. 
|}

== Tools for analyzing simulation results ==

The following command line tools are provided for analysis after running a weighted ensemble simulation (and collecting the results in an HDF5 file).

With the exception of the plotting tool <tt>plothist</tt>, all analysis tools read from and write to ''HDF5'' type files.

{| class="wikitable sortable"
!       Command               !!           Function
|-
| [[man:w_assign|<tt>w_assign</tt>]]   || Assign walkers to bins and macrostates (using simulation output as input).  Must be done before some other analysis tools (e.g. w_kinetics, w_kinavg)
|-
| [[man:w_trace|<tt>w_trace</tt>]]     || Trace the path of a given walker segment over a user-specified number of simulation iterations. 
|-
| [[man:w_fluxanl|<tt>w_fluxanl</tt>]] || Calculate average probability flux into user-defined 'target' state with relevant statistics.
|-
| [[man:w_pdist|<tt>w_pdist</tt>]] || Construct a probability distribution of results (e.g. progress coordinate membership) for subsequent plotting with <tt>plothist</tt>.
|-
| [[man:plothist|<tt>plothist</tt>]]   || Tool to plot output from other analysis tools (e.g. <tt>w_pdist</tt>).
|}

== General Command Line Options ==

The following arguments are shared by all command line tools:

 -r config file, --rcfile config file

: Use ''config file'' as the configuration file ('''Default:''' File named '''west.cfg''')

 --quiet, --verbose, --debug

: Specify command tool output verbosity ('''Default:''' quiet mode)

 --version

: Print WESTPA version number and exit

 -h, --help

: Output the help information for this command line tool and exit


=== A note on specifying a configuration file ===

A ''configuration file'', which should be stored in your simulation root directory, is read by all command line tools. The ''configuration file'' specifies parameters for general simulation setup, as well as the ''hdf5'' file name where simulation data is stored and read by analysis tools.

If not specified, the '''default configuration file''' is assumed to be named '''west.cfg'''.

You can override this to use a specified ''file'' by either:

* Setting the environmental variable '''<tt>WESTRC</tt>''' equal to ''file'':
 export WESTRC="file"
* Including the command line argument <code>-r file</code>

== Work Manager Options ==

Note: See [[WWMGR_overview|wwmgr overview]] for a more detailed explanation of the work manager framework.

Work managers a used by a number of command-line tools to process more complex tasks, especially in setting up and running simulations (i.e. <tt>w_init</tt> and <tt>w_run</tt>) - in general, work managers are involved in tasks that require multiprocessing and/or tasks distributed over multiple nodes in a cluster.

The following command-line tools make use of work managers:

* [[man:w_init|<tt>w_init</tt>]]
* [[man:w_run|<tt>w_run</tt>]]

=== General work manager options ===

The following are general options used for specifying the type of work manager and number of cores:

  --wm-work-manager work_manager
: Specify which type of work manager to use, where the possible choices for <tt>work_manager</tt> are: {<tt>processes</tt>, <tt>serial</tt>, <tt>threads</tt>, <tt>mpi</tt>, or <tt>zmq</tt>}.  See the [[WWMGR_overview|wwmgr overview page]] for more information on the different types of work managers ('''Default:''' <tt>'processes'</tt>)
;<code>'''--wm-n-workers ''n_workers''''' </code>
: Specify the number of cores to use as <tt>''n_workers''</tt>, if the work manager you selected supports this option (work managers that do not will ignore this option).  If using an <tt>'mpi'</tt> or <tt>'zmq'</tt> work manager, specify <tt>'--wm-n-workers=0'</tt> for a dedicated server ('''Default:''' Number of cores available on machine)

The <tt>'mpi'</tt> work manager is generally sufficient for most tasks that make use of multiple nodes on a cluster.  The <tt>'zmq'</tt> work manager is preferable if the <tt>mpi</tt> work manager does not work properly on your cluster or if you prefer to have more explicit control over the distribution of communication tasks on your cluster.  

=== ZeroMQ (zmq) work manager ===

The ZeroMQ work manager offers a number of additional options (all of which are optional and have default values).  All of these options focus on whether the zmq work manager is set up as a server (i.e. task distributor/ventilator) or client (task processor)

;<code>'''--wm-zmq-mode ''mode'''''</code>
: Options: {<tt>'server'</tt> or <tt>'client'</tt>}. Specify whether the ZMQ work manager on this node will operate as a ''server'' or a ''client'' ('''Default:''' <tt>'server'</tt>)

;<code>'''--wm-zmq-info-file ''info_file''''' </code>
: Specify the name of a temporary file to write (as a server) or read (as a client) socket connection endpoints ('''Default:''' ''server_'x'.json'', where 'x' is a unique identifier string)

;<code>'''--wm-zmq-task-endpoint ''task_endpoint''''' </code>
: Explicitly use <tt>''task_endpoint''</tt> to bind to (as server) or connect to (as client) for task distribution ('''Default:''' A randomly determined endpoint that is written or read from the specified <tt>''info_file''</tt>)

;<code>'''--wm-zmq-result-endpoint ''result_endpoint''''' </code>
: Explicitly use <tt>''result_endpoint''</tt> to bind to (as server) or connect to (as client) to distribute and collect task results ('''Default:''' A randomly determined endpoint that is written to or read from the specified <tt>''info_file''</tt>)

;<code>'''--wm-zmq-announce-endpoint ''announce_endpoint''''' </code>
: Explicitly use <tt>''announce_endpoint''</tt> to bind to (as server) or connect to (as client) to distribute central announcements ('''Default:''' A randomly determined endpoint that is written to or read from the specified <tt>''info_file''</tt>)

;<code>'''--wm-zmq-heartbeat-interval ''interval''''' </code>
: If a server, send an 'I'm alive' ping to connected clients every <tt>''interval''</tt> seconds; If a client, expect to hear a server ping every approximately <tt>''interval''</tt> seconds, or else assume the server has crashed and shutdown ('''Default:''' 600 seconds)

;<code>'''--wm-zmq-task-timeout ''timeout''''' </code>
: Kill worker processes/jobs after that take longer than <tt>''timeout''</tt> seconds to complete ('''Default:''' no time limit)

;<code>'''--wm-zmq-client-comm-mode ''mode''''' </code>
: Use the communication mode, <tt>''mode''</tt>, (options: {<tt>'ipc'</tt> for Unix sockets, or <tt>'tcp'</tt> for TCP/IP sockets}) to communicate with worker processes ('''Default:''' <tt>''ipc''</tt>)
