We have streamlined the installation of WESTPA by leveraging conda-forge for the package distribution.  Described below are several scenarios that may be pertinent to your compute environment.

# User has Miniconda or Anaconda installed

In this scenario, you can perform the WESTPA installation in one of two ways:

**1.  Inside a virtual environment**

**_Important Note:_** The recommended syntax for activating a virtual environment changed for newer versions of Miniconda and Anaconda.  The steps below assume that you are using conda 4.4 or newer and that you have configured your shell appropriately by executing

<pre>
. $INSTALLATION_PREFIX/etc/profile.d/conda.sh
</pre>

where `$INSTALLATION_PREFIX` is the top installation directory for Miniconda or Anaconda.  For older versions of conda, you can follow the same instructions below but replacing `conda activate` with `source activate` and `conda deactivate` with `source deactivate`.

Installing packages into a conda environment is considered the best practice approach.  This method works even if the user does not have write permission within the Python installation prefix (for example, if you do not have `sudo` priviledge).  In this case, the environment will be installed within the user's `$HOME` directory.  WESTPA can be installed into a conda environment named `westpa-2017.10` by executing the following commands on a terminal

<pre>
conda create --yes -c conda-forge -n westpa-2017.10 westpa

conda activate westpa-2017.10

export conda_env=westpa-2017.10
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"

mkdir -p $ENV_PREFIX/etc/conda/activate.d
mkdir -p $ENV_PREFIX/etc/conda/deactivate.d
touch $ENV_PREFIX/etc/conda/activate.d/env_vars.sh
touch $ENV_PREFIX/etc/conda/deactivate.d/env_vars.sh

cat << EOC >> $ENV_PREFIX/etc/conda/activate.d/env_vars.sh 
. $(dirname $(dirname `which python2.7`))/$conda_env/westpa.sh
EOC

conda deactivate
</pre>

The workflow for using WESTPA will consist of the following steps

<pre>
conda activate westpa-2017.10

{Perform WESTPA simulations}
   
conda deactivate
</pre>

where `{Perform WESTPA simulations}` is where you perform your molecular dynamics sampling, for example, and the `conda activate westpa-2017.10` and `conda deactivate` are the standard commands for _powering up_ and for _powering down_ your virtual environment, respectively.

 **2.  As a package within Miniconda or Anaconda**

This approach only works if you have write permission within the Python installation prefix (for example, if you have `sudo` privilege or if Python was installed within your `$HOME`.  WESTPA installation uses the standard `conda install <package>` syntax:

<pre>
conda install -c conda-forge westpa
</pre>

To initialize the WESTPA environment prior to performing simulations, you need to execute the following commands

<pre>
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
. $ENV_PREFIX/westpa-2017.10/westpa.sh
</pre>

These commands can be placed inside your `~/.bashrc` file.  The WESTPA environment then will automatically initialize every time you log in.

The workflow for using WESTPA (as in install option 1) will consist of the following steps

<pre>
conda activate westpa-2017.10

{Perform WESTPA simulations}
   
conda deactivate
</pre>

where `{Perform WESTPA simulations}` is where you perform your molecular dynamics sampling, for example, and the `conda activate westpa-2017.10` and `conda deactivate` are the standard commands for _powering up_ and for _powering down_ your virtual environment, respectively.

# User does not have Miniconda or Anaconda installed

In this case, we provide a script that will install Miniconda followed by WESTPA.  The script can be downloaded from the WESTPA git repo by executing the following on a terminal

    curl -LO https://raw.githubusercontent.com/westpa/westpa/master/miniconda_install_westpa.sh

Next, run the script using

    ./miniconda_install_westpa.sh <INSTALLATION_PREFIX>

where `<INSTALLATION_PREFIX>` is the directory path where you want to install Miniconda and where you have write permission.  For example, this can be `$HOME/my_packages/Miniconda2`.  Following installation of Miniconda, the script will automatically install WESTPA into a virtual environment named `westpa-2017.10` using

    conda create --yes -n westpa-2017.10 westpa

Note that you don't need to execute the above command.  This is all taken care of inside the provided script and mirrors exactly the commands shown in the above section **1.  Inside a virtual environment**.  The syntax for activating a virtual environment changed for newer versions of Miniconda and Anaconda.  To configure your shell for the new syntax, be sure to execute the commands shown at the completion of the script.  One can add these commands to `~/.bashrc` so that the configuration is automatically taken care of upon login.  Assuming conda is configured correctly, 

    conda activate westpa-2017.10

will make the WESTPA tools available on the command line.  To exit the WESTPA environment after completing WESTPA simulations, you execute the standard `conda deactivate`.  

The provided installation script is well documented internally with step-wise comments.  It is a good starting point if you are interested in understanding the installation workflow or in a Bash scripting example. 




