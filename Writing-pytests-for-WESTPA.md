If you would like to develop a pytest for WESTPA, please follow these recommendations:
* Adhere to the uniform test style (see example pytest below)
* Re-initialize the entire RC object. In any setup/teardown methods of a test or in pytest fixture and its associated finalizer, you need to reset the global `westpa.rc` object to avoid side effects that could cause subsequent tests to inherit incorrect state. The easiest way to do this is to call `westpa.rc = westpa.core._rc.WESTRC()` at the start of the test and then during the cleanup. It is also recommended to reset any environment variables, for example `del os.environ['WEST_SIM_ROOT']`.
* Avoid explicit comparison of floating point numbers. There are various methods available to compare floating point scalars and arrays. See:
   * [Numpy Testing](https://numpy.org/doc/stable/reference/routines.testing.html) e.g `np.testing.assert_allclose` for array comparisons
   * [Python Unit Test methods](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertAlmostEqual) such as `assertAlmostEqual`
   * [pytest `approx` method](https://docs.pytest.org/en/stable/reference.html#pytest-approx)

Below is an example of a pytest that has been developed for the WESTPA command-line tool, `w_init`:
 
# Example: `test_w_init.py`

## Identifying what to test

To write a test, we first need to identify the expected behavior of what we're trying to test, i.e. what output it should produce for a given set of inputs. `w_init` is a tool to initialize a WESTPA simulation (more details available [here](https://github.com/westpa/westpa/wiki/man%3Aw_init)) which takes in a number of initial setup parameters and uses them to build an HDF5 file corresponding to an initialized WESTPA simulation.

More specifically, `w_init` takes in:
* Basis states
* Target states
* A WESTPA configuration file
* A number of segments per state
* A verbosity flag
* Various other parameters such as work-manager specific flags which exist, but are outside of the scope of this.

and produces:
* An output HDF5 file corresponding to the initialized simulation

Our success condition will be that this output HDF5 file was generated, and that it has the correct contents.

**NB:** If you're familiar with using `w_init`, you may not always explicitly set all these flags, and just use the default options. However, in our unit test, we will still need to explicitly set these (except for the various other flags mentioned).

## Writing a test

### Test style and layout
Generally speaking, a test for any of the WESTPA tools should:

* Import the tool's `entry_point()`
* Define a class which holds methods for each of the tool's tests, each of which should:
  * If the test requires baseline data or configuration, load it from a `Fixture`
  * Call the tool from its `entry_point()`, using `mock.patch()` to simulate command line arguments
  * Check whether it ran successfully, raising an `Exception` if not

#### Aside: PyTest naming conventions

PyTest relies on the files, classes, and methods your tests live in following certain naming conventions in order to be able to find them. More details on this is available in the [PyTest documentation](https://docs.pytest.org/en/stable/goodpractices.html).

**TODO:** We should standardize test naming conventions somewhere, probably on this page

### Test code

**TODO:** Replace the link to the test with a link to the test in the WESTPA repository once [PR #136](https://github.com/westpa/westpa/pull/136) is merged.

The full test code is available [here](https://github.com/jeremyleung521/westpa/blob/westpa-2.0-tests/tests/test_tools/test_init.py).

Let's examine a few parts of this in more detail.

### Importing the tool's `entry_point()`
```python
from westpa.cli.core.w_init import entry_point
```

The command line tools are Python modules, which are exposed to the command line via their `entry_point()` functions. We want to directly test the Python modules -- otherwise, if we try to emulate calling the tool from the command line with something like `subprocess`, we may inadvertently be testing things like our shell configuration. While that may be a useful test, _unit_ tests should generally focus on testing the smallest functional _unit_.

### Defining a test class and loading data
```python
class Test_W_Init:
    def test_run_w_init(self, ref_cfg):
```

This class `Test_W_Init` stores the methods we will use to test the `w_init` tool. Although in this case, we only have one test function, one could imagine testing a different tool which has multiple different functionalities. The tests for the different functionalities could be grouped under one class for the tool.

In the body of this class we have a single method `test_run_w_init`, which tests running the `w_init` tool. This function takes `ref_cfg` as an argument.

#### Aside: fixtures

`ref_cfg` is something from PyTest called a fixture. Fixtures are ways of loading in predefined data/baseline state for your tests. They are defined in a file called `conftest.py`, which PyTest will make available to tests in that directory. More details on `conftest` are available [here](https://docs.pytest.org/en/2.1.0/plugins.html), and more details on fixtures in general are available [here](https://docs.pytest.org/en/stable/fixture.html).

This fixture is defined in [`test_tools/conftest.py:ref_cfg`](https://github.com/jeremyleung521/westpa/blob/westpa-2.0-tests/tests/test_tools/conftest.py). If a fixture is passed as an argument to a test, as we've done in `test_run_w_init`, it will be run and loaded in when the test starts. This fixture, in particular, handles copying over a baseline `west_init_ref.cfg` file, which is the config file `w_init` needs to run. It also handles keeping track of paths to the `west.h5` file `w_init` should generate, and the reference which we will compare against.

### Simulating command-line arguments

Many (most? all?) WESTPA tools require some parameters, typically passed as command line arguments. Since we're calling the tool directly via its `entry_point()`, we need to simulate passing these arguments to `argparse`, which is what would normally handle them.

We can do this with `mock.patch()`, as below, which will directly inject parameters into the namespace of the argument parser before calling entry point:
```python
        with mock.patch(
            target='argparse.ArgumentParser.parse_args',
            return_value=argparse.Namespace(
                force=True,
                rcfile=self.cfg_filepath,
                bstate_file=None,
                verbosity='debug',
                bstates=['initial,1.0'],
                tstate_file=None,
                tstates=None,
                segs_per_state=1,
                shotgun=False,
        )):

            entry_point()

```

This is just calling the tool's `entry_point()`, and setting the parameters passed to it since it's not being called via command-line, and thus they're not being set via command-line.

**NB:** You'll see a number of arguments are set to None, and I'm also setting some unused parameters (like `shotgun`). We're effectively clobbering the namespace these arguments would be put into, so we need to **explicitly set all parameters** since defaults will not be set for us!

It's worth being aware that, by injecting these variables directly into the namespace, we're bypassing any logic the argument parser may have for setting/validating these. That's not necessarily a good or a bad thing -- a case could be made either way.

### Determining whether the test passed or failed

By this point, we've loaded in our data and tried to run `w_init`. As mentioned before, the goal of `w_init` is to generate a `west.h5` file containing initialized data. If this file was generated successfully, then the test was a success.

To check this, we compare the h5 file to a reference h5 file by doing
```python
diff = H5Diff(self.ref_h5_filepath, self.h5_filepath)
diff.check()
```

**NB:** It can be risky to check whether two generated files (particularly H5 files, but any data from a simulation) are the "same" by checking whether they are identical byte-wise. Things like execution timestamps or normal numerical imprecision in floating point representations of numbers may cause equality checks like that to fail, when really the files contain the same information. 

This is addressed here by using `H5Diff` to compare the contents of the `w_init`-generated H5 file with a hand-generated reference H5 file. `H5Diff` tries to manage comparing the contents of two HDF5 files, while keeping the above note in mind.

At this point, the test is complete -- if the files are different, `diff.check()` will throw an `AssertionError`, which will correctly fail the test. If the files are the same, then `diff.check()` will just quietly return, and the test will complete and pass.

### Full test code

This is provided as a reference, in case the referenced code changes and this article is not updated.

```python
import argparse

from h5diff import H5Diff

from westpa.cli.core.w_init import entry_point
from unittest import mock


class Test_W_Init:
    def test_run_w_init(self, ref_cfg):
        '''Tests initialization of a WESTPA simulation system from a prebuilt .cfg'''
        # This test is named in such a way so it always runs before test_w_assign.py. It will fail otherwise.

        with mock.patch(
            target='argparse.ArgumentParser.parse_args',
            return_value=argparse.Namespace(
                force=True,
                rcfile=self.cfg_filepath,
                bstate_file=None,
                verbosity='debug',
                bstates=['initial,1.0'],
                tstate_file=None,
                tstates=None,
                segs_per_state=1,
                shotgun=False,
            ),
        ):

            entry_point()

        # h5 files contain some internal information that includes timestamps, so I can't just compare md5 checksums
        #   to ensure that w_init is producing the same output.
        # Instead, use my H5Diff class.
        # If the checked contents differ, an AssertionError will be raised.
        diff = H5Diff(self.ref_h5_filepath, self.h5_filepath)
        diff.check()
```