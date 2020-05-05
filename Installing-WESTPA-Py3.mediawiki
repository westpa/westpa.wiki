
==Installing WESTPA==

We have streamlined the installation of WESTPA by leveraging conda-forge for the package distribution.  Described below are several scenarios that may be pertinent to your compute environment.

===User has Miniconda or Anaconda installed===

In this scenario, you can perform the WESTPA installation in one of two ways:

====Inside a virtual environment====

''Important Note:'' The recommended syntax for activating a virtual environment changed for newer versions of Miniconda and Anaconda.  The steps below assume that you are using conda 4.4 or newer and that you have configured your shell appropriately by executing

<code>
. $INSTALLATION_PREFIX/etc/profile.d/conda.sh
</code>
<br>

where <code>$INSTALLATION_PREFIX</code> is the top installation directory for Miniconda or Anaconda.  For older versions of conda, you can follow the same instructions below but replacing <code>conda activate</code> with <code>source activate</code> and <code>conda deactivate</code> with <code>source deactivate</code>.

Installing packages into a conda environment is considered the best practice approach.  This method works even if the user does not have write permission within the Python installation prefix (for example, if you do not have <code>sudo</code> priviledge).  In this case, the environment will be installed within the user's <code>$HOME</code> directory.  You may need to update conda and the base environment first using
<br>
<code>
conda update conda
</code>
<br>
<code>
conda update --all
</code>
<br>
WESTPA can be installed into a conda environment named <code>westpa-2017.10</code> by executing the following commands on a terminal
<br>
<code>
conda create --yes -c conda-forge -n westpa-2017.10 westpa
</code>
<br>
<code>
conda activate westpa-2017.10
</code>
<br>
<code>
export conda_env=westpa-2017.10
</code>
<br>
<code>
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
</code>
<br>
<code>
mkdir -p $ENV_PREFIX/etc/conda/activate.d
</code>
<br>
<code>
mkdir -p $ENV_PREFIX/etc/conda/deactivate.d
</code>
<br>
<code>
touch $ENV_PREFIX/etc/conda/activate.d/env_vars.sh
</code>
<br>
<code>
touch $ENV_PREFIX/etc/conda/deactivate.d/env_vars.sh
</code>
<br>
<code>
cat << EOC >> $ENV_PREFIX/etc/conda/activate.d/env_vars.sh 
</code>
<br>
<code>
. $(dirname $(dirname `which python2.7`))/$conda_env/westpa.sh
</code>
<br>
<code>
EOC
</code>
<br>
<code>
conda deactivate
</code>
<br>

The workflow for using WESTPA will consist of the following steps

<br>
<code>
conda activate westpa-2017.10
</code>
<br>
<code>
{Perform WESTPA simulations}
</code>
<br>
<code>
conda deactivate
</code>
<br>

where <code>{Perform WESTPA simulations}</code> is where you perform your molecular dynamics sampling, for example, and the <code>conda activate westpa-2017.10</code> and <code>conda deactivate</code> are the standard commands for ''powering up'' and for ''powering down'' your virtual environment, respectively.

====As a package within Miniconda or Anaconda====

This approach only works if you have write permission within the Python installation prefix (for example, if you have <code>sudo</code> privilege or if Python was installed within your <code>$HOME</code>.  You may need to update conda and the base environment first using
<br>
<code>
conda update conda
</code>
<br>
<code>
conda update --all
</code>
<br>

WESTPA installation uses the standard <code>conda install <package></code> syntax:
<br>
<code>
conda install -c conda-forge westpa
</code>
<br>
To initialize the WESTPA environment prior to performing simulations, you need to execute the following commands
<br>
<code>
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
</code>
<br>
<code>
. $ENV_PREFIX/westpa-2017.10/westpa.sh
</code>
<br>

These commands can be placed inside your <code>~/.bashrc</code> file.  The WESTPA environment then will automatically initialize every time you log in, and the tools will become available for use.

===User does not have Miniconda or Anaconda installed===

In this case, we provide a script that will install Miniconda followed by WESTPA.  The script can be downloaded from the WESTPA github repository by executing the following on a terminal
<br>
<code>
    curl -LO https://raw.githubusercontent.com/westpa/westpa/master/miniconda_install_westpa.sh
</code>
<br>
Next, change the script to be executable and run it using
<br>
<code>
    chmod +x miniconda_install_westpa.sh
</code>
<br>
<code>
    ./miniconda_install_westpa.sh <INSTALLATION_PREFIX>
</code>
<br>

where <code><INSTALLATION_PREFIX></code> is the directory path where you want to install Miniconda and where you have write permission.  For example, this can be <code>$HOME/my_packages/Miniconda2</code>.  Following installation of Miniconda, the script will automatically install WESTPA into a virtual environment named <code>westpa-2017.10</code> using
<br>
<code>
    conda create --yes -n westpa-2017.10 westpa
</code>
<br>

Note that you don't need to execute the above command.  This is all taken care of inside the provided script and mirrors exactly the commands shown in the above section '''Inside a virtual environment'''.  The syntax for activating a virtual environment changed for newer versions of Miniconda and Anaconda.  To configure your shell for the new syntax, be sure to execute the commands shown at the completion of the script.  One can add these commands to <code>~/.bashrc</code> so that the configuration is automatically taken care of upon login.  Assuming conda is configured correctly, 
<br>
<code>
    conda activate westpa-2017.10
</code>
<br>

will make the WESTPA tools available on the command line.  To exit the WESTPA environment after completing WESTPA simulations, you execute the standard <code>conda deactivate</code>.  

The provided installation script is well documented internally with step-wise comments.  It is a good starting point if you are interested in understanding the installation workflow or in a Bash scripting example. 

==Using external Python packages with WESTPA==

If a user wishes to utilize a Python package such as OpenMM or MDTraj while running WESTPA, a separate conda environment can be created with WESTPA and the desired packages.  An example of how this can be done is shown below.
<br>
<code>
    conda create -n westpa-openmm -c conda-forge -c omnia westpa=2017.10 openmm mdtraj
</code>
<br>
Where <code>westpa-openmm</code> is the name given to this unique environment.  The user will now be able to use OpenMM and MDTraj within WESTPA by activating that environment with <code>conda activate westpa-openmm</code>.  Similarly, the environment can be deactivated with <code>conda deactivate</code>.

Creating such an environment is necessary for completing the [[Basic NaCl tutorial|https://github.com/westpa/westpa_tutorials]] found in our suite of tutorials.

