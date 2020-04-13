Before installing WESTPA, you must have either [[Anaconda|https://www.anaconda.com/distribution/]] or [[Miniconda|https://docs.conda.io/en/latest/miniconda.html]] installed and activated:

<code>conda update conda</code><br>
<code>conda update --all</code><br>
<code>conda init $(basename $SHELL)</code><br>

For most users, WESTPA can be installed by entering the following command: 

<code>conda create -n westpa -c conda-forge westpa</code>

If you need other packages in your environment, such as [[OpenMM|http://openmm.org/]] or [[MDTraj|http://mdtraj.org/1.9.3/]], you can name those at the end of the command above to include them in your new environment.  [[AmberTools|https://anaconda.org/AmberMD/ambertools]] and [[GROMACS|https://anaconda.org/bioconda/gromacs]] can also be installed in this way.

To use WESTPA, first activate your conda environment and then run the following command:

<code>. $(dirname $(dirname `which python2.7`))/$conda_env/westpa-2017.10/westpa.sh</code>

<code>
. $(dirname $(dirname `which python3`))/westpa-2020.01/westpa.sh
</code>

You can add the above command to your <code>.bashrc</code> file so that WESTPA will be initialized any time you open a new terminal session.

If you are having trouble installing WESTPA or want more detailed instructions, see the [[Installing WESTPA]] page.


