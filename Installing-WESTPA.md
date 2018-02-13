We have streamlined the installation of WESTPA by leveraging conda-forge for the package distribution.  Described below are several scenarios that may be pertinent to your compute environment.

# User has Miniconda or Anaconda installed

In this scenario, you can perform the WESTPA installation in one of two ways:

1.  inside a virtual environment using

<pre>
conda config --add channels conda-forge
conda create --yes -n westpa-2017.10 westpa

source activate westpa-2017.10
export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
. $ENV_PREFIX/westpa-2017.10/westpa.sh

{Perform WESTPA simulations}
   
source deactivate
</pre>

 2.  as a package within Miniconda or Anaconda using

<pre>
conda config --add channels conda-forge
conda install westpa

export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
. $ENV_PREFIX/westpa-2017.10/westpa.sh

{Perform WESTPA simulations}
</pre>


# User does not have Miniconda or Anaconda installed

In this case, we provide a script that will install Miniconda followed by WESTPA.  The script can be downloaded from the WESTPA git repo by executing the following on a terminal

    git clone https://github.com/westpa/westpa/miniconda_install_westpa.sh

or

    wget https://github.com/westpa/westpa/miniconda_install_westpa.sh .

Next, run the script using

    source miniconda_install_westpa.sh <INSTALLATION_PREFIX>

where `<INSTALLATION_PREFIX>` is the directory path where you want to install Miniconda.  For example, this can be `$HOME/my_packages/Miniconda2`.  The script will automatically installs WESTPA in a virtual environment using

    conda create --yes -n westpa-2017.10 westpa

To use the WESTPA environment, you will need to execute

    source activate westpa-2017.10
    export ENV_PREFIX="$(dirname $(dirname `which python2.7`))"
    . $ENV_PREFIX/westpa-2017.10/westpa.sh

To exit the WESTPA environment after finishing WESTPA simulations, you execute the standard `source deactivate`.




