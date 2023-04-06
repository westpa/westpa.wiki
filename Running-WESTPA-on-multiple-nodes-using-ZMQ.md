WESTPA is capable of highly efficient scaling across supercomputing resources, and has been previously shown to exhibit nearly perfect scaling on up to 8000 CPU cores.  Scaling a WESTPA simulation up from a simple, single-node test run to the maximum available cores requires the use of the ZeroMQ (ZMQ) work manager, a built-in task distribution system.  Work managers in WESTPA are responsible for 'farming out' calculations/tasks to as many resources as available.  For example, simulation segments ('walkers', 'trajectory walkers') in an iteration are able to run independently of each other, and given enough computing resources, could all be run at once.

It is important to note that setting up a WESTPA simulation on a supercomputing cluster is a separate task from ensuring that you are performing the appropriate calculations (i.e., that your progress coordinates calculations are correct, or that your bins are suitable for the process you are simulating), or whether your dynamics engine is coupled correctly to WESTPA, i.e., your new segments are propagated correctly from the previous iteration, and that your propagator (typically runseg.sh) can load the dynamics executable (pmemd or sander for AMBER, gmx mdrun for GROMACS, etc).

Many of the analysis tools built in to WESTPA are also capable of being run in parallel.  Kinetics calculations and statistical analysis, such as those in w_direct or w_reweight, can be computationally expensive due to the nature of the Monte Carlo bootstrap, and so distributing tasks across multiple compute nodes can greatly improve calculation time.

There are multiple work managers built in to WESTPA, including:

* "Serial": this work manager simply runs each task it is given, one at a time.  Suitable for tutorials, 'fast' analysis of simulations, debugging dynamics issues, or utilization of the ODLD propagator.
* "Threads/Processes": work managers which utilize the OS threading model to run across multiple nodes on one machine.  Suitable for systems which are not suitable for multi-node computing, or analysis run locally.  1 to N threads can be spawned.
* "ZMQ": spawns a ZeroMQ server and multiple clients, and runs N tasks on each client.  The number of clients, and the number of processes per client, can be specified at run time.

## Example Usage

Utilizing the serial or threads work manager is as simple as passing the work manager as an argument to the WESTPA program.  For example, to utilize w_run, the program responsible for running a WE simulation in serial mode, simply run:

```w_run --serial```

Likewise, for threads:

```w_run --processes```

## ZeroMQ Usage

The ZMQ work manager is slightly more complex, as it must spawn a master server and multiple clients.  The process to run a WESTPA binary with the ZMQ work manager is as follows:

1. You will create a master server by running your binary in ZMQ master node.  This initializes sockets on the master node, and creates a JSON file containing this information.  The ZMQ server requires very little memory or CPU, and so this node is still capable of running dynamics.
2. On each node you wish to run dynamics (including the node running the ZMQ server), you must spawn a ZMQ client, and it must know the location of the JSON file (so that each client is aware of both the node ID and sockets that the server is listening on).

The following points are critical:

* Depending on the cluster, step 1 may take some time.  Therefore, it is advisable to wait for the JSON file to appear before attempting to initiate client nodes (otherwise, they will fail out).  
* Launching ZMQ clients requires a method to start an executable on each client node.  This is generally going to be depend on the supercomputing cluster, as well as the queue system they have setup, in order to properly launch scripts on each node available.  Consult the user guide or admins for your cluster in order to properly launch scripts on other nodes.

## ZMQ Example on SLURM

The following example starts w_run with a ZMQ server, waits for the JSON file to appear, then utilizes tools given by SLURM to launch w_run on client nodes.  Here, we are utilizing 20 nodes, each with 28 CPUs available.

```# create an environment variable for the JSON server file
SERVER_INFO=$WEST_SIM_ROOT/west_zmq_info-$SLURM_JOBID.json
# start server
w_run --work-manager=zmq --n-workers=0 --zmq-mode=master --zmq-write-host-info=$SERVER_INFO --zmq-comm-mode=tcp &> west-$SLURM_JOBID.log &
```
Note that we fork w_run, as otherwise we cannot move forward and start the clients.  We also start 0 workers on the server process.

```# wait on host info file up to one minute
for ((n=0; n<60; n++)); do
    if [ -e $SERVER_INFO ] ; then
        echo "== server info file $SERVER_INFO =="
        cat $SERVER_INFO
        break
    fi
    sleep 1
done

# exit if host info file doesn't appear in one minute
if ! [ -e $SERVER_INFO ] ; then
    echo 'server failed to start'
    exit 1
fi
```
Here, we wait for the JSON file for up to a minute.  Once the file appears, we move forward to the next block.  Otherwise, our job fails out.  Depending on the cluster, more than a minute may be required.

```
srun -N1 -n1 $WEST_SIM_ROOT/node.sh --work-manager=zmq --zmq-mode=client --n-workers=28 --zmq-read-host-info=$SERVER_INFO --zmq-comm-mode=tcp --debug &

wait
```

srun is a SLURM-given binary which launches the given command on all of the nodes available during the job (depending on how many you have requested).  We are telling it to launch node.sh, a script which launches w_run with the arguments given in the above command.  Do note that the `--n-workers` option should be equal to the number of CPUs or GPUs you have in each node. The wait command simply waits until all processes have exited before ending the script; without it, all the processes would launch, and then the job would end.

node.sh contains the following:

```w_run "$@"```

which simply starts w_run with the arguments passed into the node.sh


## Common ZMQ Errors
The following error routinely happenswhen running large-scale simulations on our local cluster with ZMQ:
  
      Thu Feb 11 13:48:15 2021
      Iteration 689 (1500 requested)
      0 segments remain in iteration 689 (225 total)
      45 of 173 (26.011561%) active bins are populated
      per-bin minimum non-zero probability:       1.31043e-07
      per-bin maximum probability:                0.660496
      per-bin probability dynamic range (kT):     15.433
      per-segment minimum non-zero probability:   2.62087e-08
      per-segment maximum non-zero probability:   0.147805
      per-segment probability dynamic range (kT): 15.5453
      norm = 1, error in norm = 0 (0*epsilon)
      -- ERROR    [westpa.work_managers.zeromq.core.ZMQWorkManager.44cf5bca-d8ef-4687-911a-5b5631e44d8d] -- startup phase elapsed with no contact from workers; shutting down
      exception caught; shutting down
      -- ERROR    [w_run] -- Traceback (most recent call last):
      File "/ihome/lchong/atb43/apps/anaconda3/westpa/src/westpa/cli/core/w_run.py", line 56, in entry_point
        sim_manager.run()
      File "/ihome/lchong/atb43/apps/anaconda3/westpa/src/westpa/core/sim_manager.py", line 653, in run
        self.prepare_iteration()
      File "/ihome/lchong/atb43/apps/anaconda3/westpa/src/westpa/core/sim_manager.py", line 420, in prepare_iteration
        self.work_manager.submit(wm_ops.prep_iter, args=(self.n_iter, segments)).get_result()
      File "/ihome/lchong/atb43/apps/anaconda3/westpa/src/westpa/work_managers/core.py", line 343, in get_result
        raise self._exception.with_traceback(self._traceback)
      westpa.work_managers.zeromq.core.ZMQWorkerMissing: no workers available

It's not entirely clear what causes this, but often happen when multiple WE simulations are being run simultaneously.  These are some settings you can try:

    w_run --zmq-startup-timeout 3600 \
        --zmq-shutdown-timeout 360 \
        --zmq-timeout-factor 240 \
        --zmq-master-heartbeat 3 \
        --zmq-worker-heartbeat 120 \
        --work-manager=zmq \
        --n-workers=0 \
        --zmq-mode=master \
        --zmq-write-host-info=$SERVER_INFO \
        --zmq-comm-mode=ipc > west.log
