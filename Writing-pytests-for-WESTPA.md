If you would like to develop a pytest for WESTPA, please follow these recommendations:
* Adhere to the uniform test style (see example pytest below)
* Re-initialize the entire RC object. In any setup/teardown methods of a test or in pytest fixture and its associated finalizer, you need to reset the global `westpa.rc` object to avoid side effects that could cause subsequent tests to inherit incorrect state. The easiest way to do this is to call `westpa.rc = westpa.core._rc.WESTRC()` at the start of the test and then during the cleanup. It is also recommended to reset any environment variables, for example `del os.environ['WEST_SIM_ROOT']`.
* Avoid explicit comparison of floating point numbers. There are various methods available to compare floating point scalars and arrays. See:
   * [Numpy Testing](https://numpy.org/doc/stable/reference/routines.testing.html) e.g `np.testing.assert_allclose` for array comparisons
   * [Python Unit Test methods](https://docs.python.org/3/library/unittest.html#unittest.TestCase.assertAlmostEqual) such as `assertAlmostEqual`
   * [pytest `approx` method](https://docs.pytest.org/en/stable/reference.html#pytest-approx)

Below is an example of a pytest that has been developed for the WESTPA command-line tool, w_init:
 