You are here: [[Home|Home]] > Maintainer Documentation

***

Welcome to the pyDive Maintainer section of our wiki!
We collect administrative tasks and policies here.

## Release Workflow and Branching Model

![](http://nvie.com/img/git-model@2x.png)

Taken from Vincent Driessen's [nvie.com blog post](http://nvie.com/posts/a-successful-git-branching-model/).

## How to create new tests

pyDive uses the [py.test](http://pytest.org) framework for testing. To execute tests see [run tests](http://computationalradiationphysics.github.io/pyDive/start.html#run-tests).

All test files are located in `pyDive/test` following the naming convention `test_<name-of-test>.py`. To create a new test file copy this code into the empty file:
```python
def test_NewTest(init_pyDive):
    # your code ...
```
`init_pyDive` makes sure that pyDive is initialized before this function is called. There can be multiple test functions in one test file.

## How to update User Documentation

The compiled user documentation is located at the *gh-pages* branch. It is built by the [Sphinx tool](http://sphinx-doc.org). The *reStructuredText* source files and the Sphinx config-file `conf.py` can be found in `docs`.

#### Build and publish procedure

Clone *gh-pages* branch:
```
cd docs/
mkdir -p _build/html
cd _build/html
git clone git@github.com:ComputationalRadiationPhysics/pyDive.git .
git checkout gh-pages
```
Building docs:
```
cd docs
make html
make latexpdf
cp _build/latex/pyDive.pdf _build/html/
```
Publishing:
```
cd docs/_build/html
git add -A
git commit
git push
```

If you update the master branch upload it to pip:
```
python setup.py sdist upload
```

#### Policies
* Prefer placing your docs in *docstrings* instead of \*.rst files directly when possible. This helps developers to update them quickly and gives IDEs the chance to display a help message. *docstrings* should especially be used for package, module and interface descriptions.
* Don't forget to build the pdf version!