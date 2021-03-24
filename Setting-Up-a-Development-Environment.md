This page is a stub detailing instructions for setting up a WESTPA development environment.

## Getting Started

1. Set up a development conda environment

    `conda create -n westpa-dev python=3.7`

1. Clone repo

    `git clone https://github.com/westpa/westpa`

1. Check out the latest development branch

    `git checkout westpa-2.0-restruct`

    **At time of writing, this is correct, but verify you're checking out the right branch!** 

1. Create development branch

    `git checkout -b dev`

1. Install, with support for tests.

    ```
    cd westpa
    python3 -m pip install -e ".[tests]"
    ```

    Can add `".[tests,mpi]"` to build with MPI support

1. Run tests to verify installation was successful.

    `python3 -m pytest`

    **NOTE:** If you installed WESTPA without MPI support, then this will throw an error when trying to collect the MPI tests, since `mpi4py` will not be installed. To run the tests anyways, add the `--continue-on-collection-errors` flag to the pytest invocation.


## TODO:
- [x] Installing in 'editable mode' with `pip install -e .[tests]`
    By default, when you install a package it throws the current state into site-packages. Installing with `-e` puts a symlink in site-packages, so your local changes will be reflected whenever you modify your working version.

    This is useful for developing + testing, since the tests import the system version of WESTPA. So, if you install WESTPA in this way, then when you run the tests, you're accurately testing against your currently installed version.

    If there's a better way of doing this, please don't hesitate to add it!

- [ ] Platform-specific dependencies?
    - What's supported on what platforms? Is MPI supported on all linux/windows/mac? ZMQ?
    - MPI+Mac does not appear to work out of the box, so we should either provide instructions on getting it working or document that as expected behavior (**and we should confirm that's the case for other people, and not a local issue w/ my configuration**)

- [ ] Supported python versions
    - The tests currently appear to require Python3.7 on macOS 10.15 and many fail on 3.8/3.9 [(see this CI run)](https://github.com/jeremyleung521/westpa/runs/2178528315?check_suite_focus=true#step:6:280). This is partially documented in [Issue #114](https://github.com/westpa/westpa/issues/114).