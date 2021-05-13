
<tt>w_direct</tt> supports parallelization (see [[WESTPA-Tools#Work_Manager_Options|general work manager options]] for more on command line options to specify a work manager).

== Overview (STUB) ==

usage: w_direct [-h] [-r RCFILE] [--quiet | --verbose | --debug] [--version]
                [--max-queue-length MAX_QUEUE_LENGTH]
                [--serial | --parallel | --work-manager WORK_MANAGER] [--n-workers N_WORKERS]
                [--zmq-mode MODE] [--zmq-comm-mode COMM_MODE] [--zmq-write-host-info INFO_FILE]
                [--zmq-read-host-info INFO_FILE] [--zmq-upstream-rr-endpoint ENDPOINT]
                [--zmq-upstream-ann-endpoint ENDPOINT] [--zmq-downstream-rr-endpoint ENDPOINT]
                [--zmq-downstream-ann-endpoint ENDPOINT] [--zmq-master-heartbeat MASTER_HEARTBEAT]
                [--zmq-worker-heartbeat WORKER_HEARTBEAT] [--zmq-timeout-factor FACTOR]
                [--zmq-startup-timeout STARTUP_TIMEOUT] [--zmq-shutdown-timeout SHUTDOWN_TIMEOUT]
                {help,init,average,kinetics,probs,all} ...

For WESTPA 2.0 (beta), replace <code>$WEST_ROOT/bin/w_direct</code> with <code>w_direct</code>.

optional arguments:
  -h, --help            show this help message and exit

general options:
  -r RCFILE, --rcfile RCFILE
                        use RCFILE as the WEST run-time configuration file (default: west.cfg)
  --quiet               emit only essential information
  --verbose             emit extra information
  --debug               enable extra checks and emit copious information
  --version             show program's version number and exit

parallelization options:
  --max-queue-length MAX_QUEUE_LENGTH
                        Maximum number of tasks that can be queued. Useful to limit RAM use for tasks
                        that have very large requests/response. Default: no limit.

direct kinetics analysis schemes:
  {help,init,average,kinetics,probs,all}
    help                print help for this command or individual subcommands
    init                calculate state-to-state kinetics by tracing trajectories
    average             Averages and returns fluxes, rates, and color/state populations.
    kinetics            Generates rate and flux values from a WESTPA simulation via tracing.
    probs               Calculates color and state probabilities via tracing.
    all                 Runs the full suite, including the tracing of events.