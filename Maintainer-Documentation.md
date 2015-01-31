You are here: [[Home|Home]] > Maintainer Documentation

***

Welcome to the pyDive Maintainer section of our wiki!
We collect administrative tasks and policies here.

## How to create new tests

pyDive uses the [py.test](http://pytest.org) framework for testing. To execute tests see [run tests](http://computationalradiationphysics.github.io/pyDive/start.html#run-tests).

All test files are located in `pyDive/test`, following the naming convention `test_<name-of-test>.py`. To create a new test file you can copy this code frame:
```
def test_NewTest(init_pyDive):
    # your code ...
```
`init_pyDive` makes sure that pyDive is initialized before this function is called.
