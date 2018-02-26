We have streamlined the installation of WESTPA by leveraging conda-forge for the package distribution.  Described below are several scenarios that may be pertinent to your compute environment.

# User has Miniconda or Anaconda installed

In this scenario, you can perform the WESTPA installation in one of two ways:

**1.  Inside a virtual environment**

Installing packages into a conda environment is considered the best practice approach.  This method works even if the user does not have write permission within the Python installation prefix (for example, if you do not have `sudo` priviledge).  In this case, the environment will be installed within the user's `$HOME` directory.  WESTPA can be installed into a conda environment named `westpa-2017.10` by executing the following commands on a terminal

<pre>
conda config --add channels conda-forge
conda create --yes -n westpa-2017.10 westpa

source activate westpa-2017.10

export conda_env=westpa-2017.10
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"

mkdir -p $ENV_PREFIX/etc/conda/activate.d
mkdir -p $ENV_PREFIX/etc/conda/deactivate.d
touch $ENV_PREFIX/etc/conda/activate.d/env_vars.sh
touch $ENV_PREFIX/etc/conda/deactivate.d/env_vars.sh

cat << EOC >> $ENV_PREFIX/etc/conda/activate.d/env_vars.sh 
. $(dirname $(dirname `which python2.7`))/$conda_env/westpa.sh
EOC

source deactivate
</pre>

The workflow for using WESTPA will consist of the following steps

<pre>
source activate westpa-2017.10

{Perform WESTPA simulations}
   
source deactivate
</pre>

where `{Perform WESTPA simulations}` is where you perform your molecular dynamics sampling, for example, and the `source activate westpa-2017.10` and `source deactivate` are the standard commands for _powering up_ and for _powering down_ your virtual environment, respectively.

 **2.  As a package within Miniconda or Anaconda**

This approach only works if you have write permission within the Python installation prefix (for example, if you have `sudo` privilege or if Python was installed within your `$HOME`.  WESTPA installation uses the standard `conda install <package>` syntax:

<pre>
conda config --add channels conda-forge
conda install westpa
</pre>

To initialize the WESTPA environment prior to performing simulations, you need to execute the following commands

<pre>
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
. $ENV_PREFIX/westpa-2017.10/westpa.sh
</pre>

These commands can be placed inside your `~/.bashrc` file.  The WESTPA environment then will automatically initialize every time you log in.


# User does not have Miniconda or Anaconda installed

In this case, we provide a script that will install Miniconda followed by WESTPA.  The script can be downloaded from the WESTPA git repo by executing the following on a terminal

    git clone https://github.com/westpa/westpa/miniconda_install_westpa.sh

or

    wget https://github.com/westpa/westpa/miniconda_install_westpa.sh .

Next, run the script using

    source miniconda_install_westpa.sh <INSTALLATION_PREFIX>

where `<INSTALLATION_PREFIX>` is the directory path where you want to install Miniconda and where you have write permission.  For example, this can be `$HOME/my_packages/Miniconda2`.  Following installation of Miniconda, the script will automatically install WESTPA into a virtual environment named `westpa-2017.10` using

    conda create --yes -n westpa-2017.10 westpa

Note that you don't need to execute the above command.  This is all taken care of inside the provided script and mirrors exactly the commands shown in the above section **1.  Inside a virtual environment**.  To use the WESTPA environment, you will need to execute

    source activate westpa-2017.10

before doing any simulations.  To exit the WESTPA environment after completing WESTPA simulations, you execute the standard `source deactivate`.  

The provided installation script is well documented internally with step-wise comments.  It is a good starting point if you are interested in understanding the installation workflow or in a Bash scripting example. 




