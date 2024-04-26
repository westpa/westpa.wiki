(STUB) This page details ways to install WESTPA 2.0 on hardware/software that are not officially supported on our pip or conda distributions. WESTPA 2.0 is a standard Python package, so it typically works without modification. The majority of the installation problems are caused by its dependencies (e.g., installing MDTraj). After installing MDTraj, WESTPA 2.0 should be available for installation using conda or pip, as specified in the [[installation page| https://github.com/westpa/westpa/wiki/Installing-WESTPA]].


## PPC64le
This section details steps on how to install MDTraj and other dependencies on PPC64le. After all the steps (subsections), you can return to the [[installation page| https://github.com/westpa/westpa/wiki/Installing-WESTPA]] and follow the steps to install WESTPA.

### Installing MDTraj
This is a MDTraj installation script tested on TACC Longhorn. The basic idea is to specify gcc/g++ flags for building MDTraj from source. This script also includes a line that modifies MDTraj's `setup.py` to compile without SSE2, which is an x86 instruction set absent on PPC architecture. 
```
[INSTALL]
-----------------------------------------------------------------------------------------------------
ml reset # These module-loading commands are TACC Longhorn-specific and should be modified to equivalent modules on your super-computing cluster.
ml gcc/9.1.0 
ml spectrum_mpi/10.3.0
ml python3
ml

PKG_INSTALL_DIR=`pwd`/mdtraj # Location where the MDTraj will be installed
PKG_LINK=https://github.com/mdtraj/mdtraj

mkdir -p mdtraj/lib/python3.7/site-packages/
export PYTHONPATH=${PKG_INSTALL_DIR}/lib/python3.7/site-packages/:$PYTHONPATH

git clone -b "1.9.6" --single-branch --recursive ${PKG_LINK} mdtraj-src #Pick a newer branch if needed.

cd mdtraj-src
sed -i 's/^compiler.initialize()/compiler.initialize()\ncompiler.compiler_args_sse2=[]/g' setup.py

export CC=gcc
export XCC=g++
export CFLAGS="-O3 -DNO_WARN_X86_INTRINSICS -D__SSE2__ -Wno-unused-but-set-variable -Wno-maybe-uninitialized -Wunused-variable"

python3 setup.py install --prefix=${PKG_INSTALL_DIR}
```

Test by running the following:
```
[TEST]
-----------------------------------------------------------------------------------------------------
$ ml reset
$ ml gcc/9.1.0
$ ml spectrum_mpi/10.3.0
$ ml python3
$ export PYTHONPATH=${PKG_INSTALL_DIR}/lib/python3.7/site-packages/:$PYTHONPATH
$ python3
Python 3.7.7 (default, Mar 26 2020, 15:05:49)
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import mdtraj as md
>>>
```

### Installing Other Dependencies
It might also be worth installing all the dependencies separately by using either of these commands:
```
conda install pkgconfig pep517 setuptools numpy scipy wheel cython cpython matplotlib \
  ipython pandas sympy nose pyyaml pyzmq pillow ipykernel tqdm pytables pytest pytest-cov \
  astunparse h5py pyparsing pybind11 pythran numexpr
```
OR
```
$ ml reset
$ ml python3
$ python3 -m pip install pkgconfig pep517 setuptools numpy scipy wheel cython cpython matplotlib \
  ipython pandas sympy nose pyyaml pyzmq pillow ipykernel tqdm tables pytest pytest-cov \
  astunparse h5py pyparsing pybind11 pythran numexpr
```

### Other Troubleshooting Tips for PPC64le

In the odd case where you hit an error while installing WESTPA 2.0, add the following flag before rebuilding:
```
export LDFLAGS="-shared $LDFLAGS"
```

## MacOS aarch64 (Apple Silicon)
This section details steps on how to install MDTraj and other dependencies on MacOS aarch64 (Apple Silicon). After all the steps (subsections), you can return to the [[installation page| https://github.com/westpa/westpa/wiki/Installing-WESTPA]] and follow the steps to install WESTPA.

### Installing MDTraj
Since it is difficult to compile MDTraj from scratch on aarch64, we suggest first installing MDTraj through conda. Then, you can install WESTPA and the rest of the dependencies using conda.

1) Run ```conda install -c conda-forge mdtraj``` to install a pre-compiled version of MDTraj for aarch64.
2) Run ```conda install -c conda-forge westpa``` to install a pre-compiled version of WESTPA for aarch64.

Instead of step 2, you can follow the steps [[here| https://github.com/westpa/westpa/wiki/Setting-Up-a-Development-Environment]] to install WESTPA and the other dependencies using pip (from GitHub or PyPI).


NOTE: You might have to manually install ``hdf5`` for the installation to run properly. One of our upstream dependencies (PyTables) requires building from source on Apple Silicon. You may install it with [https://brew.sh/ homebrew] ``brew install hdf5`` or in conda ``conda install hdf5`` before installing ``westpa``.