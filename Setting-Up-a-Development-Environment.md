This page is a stub detailing instructions for setting up a WESTPA development environment. While it is recommended you clone our latest changes from GitHub, you can also install an older (frozen) version of the beta via pip or Conda. If you're not on unix-x86 (or unix-arm64 with emulation), see the [[alternate installation instructions|Setting Up a Development Environment#Alternate Installation Instructions]] section.

## Installing from GitHub Source Files(Recommended)

It is assumed that you have a GCC Compiler installed if you decide to install from GitHub. (For Ubuntu, run ```sudo apt install build-essential``` to install)

1. Set up and activate a development conda environment (Python 3.7 or higher, Python 3.7 required for MacOS >=10.15 to complete all tests.)
    ```
    conda create -n westpa-dev python=3.7
    conda activate westpa-dev
    ```
1. Clone the latest development branch 

    `git clone -b westpa-2.0-restruct https://github.com/westpa/westpa.git`

    **At time of writing, this is correct, but verify you're checking out the right branch!** 

1. Create a new development branch

    ```
    cd westpa
    git checkout -b dev_branch
    ```

1. Install, with support for tests.

    ```
    python3 -m pip install -e ".[dev]"
    ```

   Alternatively, you can run `python3 -m pip install -e ".[dev,mpi]"` to install the mpi version as well.

1. This also enables installing the hook for pre-commit linting.

    ```
    pre-commit install
    ```


1. Run tests to verify installation was successful.

    ```
    python3 -m pytest
    ```

    **NOTE:** If you installed WESTPA without MPI support, then this will throw an error when trying to collect the MPI tests, since `mpi4py` will not be installed. To run the tests anyways, add the `--continue-on-collection-errors` flag to the pytest invocation.

## Installing with Conda

1. Set up and activate a development conda environment (Python 3.7 or higher, Python 3.7 required for MacOS >=10.15 to use the "processes" work manager (See below).)
    ```
    conda create -n westpa-dev python=3.7
    conda activate westpa-dev
    ```

1. Install WESTPA v2.0dev1

    `conda install -c conda-forge/label/westpa_dev -c conda-forge westpa=2.0dev1`

    If you're having trouble installing, run `conda config --add channels conda-forge` to add `conda-forge` as one of the channels to look for dependencies.

    **At time of writing, v2.0dev1 contains changes up until d738f18, but check to see if a newer beta is released!** 
    

## Installing with PIP

1. Set up and activate a development conda environment (Python 3.7 or higher, Python 3.7 required for MacOS >=10.15  to use the "processes" work manager (See below).)
    ```
    conda create -n westpa-dev python=3.7
    conda activate westpa-dev
    ```

1. Install WESTPA v2.0dev1

    `python -m pip install westpa==2.0.dev1`

    **At time of writing, v2.0dev1 contains changes up until d738f18, but check to see if a newer beta is released!** 

## Alternate Installation Instructions
Instructions/Suggestions for installing on alternate hardware/software such as PPC64le. See the [[Alternate Installation Instructions]] page.

## TODO:
- [x] Installing in 'editable mode' with `pip install -e .[dev]`
    By default, when you install a package it throws the current state into site-packages. Installing with `-e` puts a symlink in site-packages, so your local changes will be reflected whenever you modify your working version.

    This is useful for developing + testing, since the tests import the system version of WESTPA. So, if you install WESTPA in this way, then when you run the tests, you're accurately testing against your currently installed version.

    If there's a better way of doing this, please don't hesitate to add it!

- [ ] Platform-specific dependencies?
    - What's supported on what platforms? Is MPI supported on all linux/windows/mac? ZMQ?
    - MPI+MacOS does not appear to work out of the box, so we should either provide instructions on getting it working or document that as expected behavior (**and we should confirm that's the case for other people, and not a local issue w/ my configuration**)    
    - The tests currently appear to require Python3.7 on macOS >=10.15 and many fail on 3.8/3.9 [(see this CI run)](https://github.com/jeremyleung521/westpa/runs/4412982432?check_suite_focus=true#step:6:280). This is partially documented in [Issue #114](https://github.com/westpa/westpa/issues/114).
    - The problems above is related to the fact that >=py3.8 now uses [spawn](https://docs.python.org/3/library/multiprocessing.html#contexts-and-start-methods) to create multi-processes instead of fork. This breaks the "processes" work manager. Using the "serial" or "threads" work manager should alleviate the issue.