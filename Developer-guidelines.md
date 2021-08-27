When contributing to this library, please consider the following:
* Write for Python 3
* Use consistent style (["Best of best practices"](https://gist.github.com/sloria/7001839) and the [PEP 8 style guide](https://www.python.org/dev/peps/pep-0008/) are good starting points)

### Philosophy
* Build tools that you want others to build for you
* Prioritise working software over comprehensive documentation (but do include essential information on parameters and call sequence in the function docstring headers)
* Create a minimum viable product (smallest tool that will do the job) first and develop further from there on
* Design incrementally: commit (small) changes often. It makes it easier to keep track of what you're doing and revert changes if need be.
* Anybody can fix anything. This is a collaborative project, so take on any To Do you think you can tackle, raise issues if you find any and submit code you believe will be useful for more people.

### Workflow
0. Optional: Create an issue for a bug or missing feature (tag it with ISPy project so it automatically ends up on the project board).
1. Pick one (**and only one**) To Do and create a branch to work on it
2. Import/edit code on the branch as need be and comment the changes when comitting
3. Push to GitHub
4. When you feel you're done: open a pull request for review
5. Once approved: merge the pull request into master, delete the branch and you're done!

### Developing
* Link to your ISPy folder (the one you cloned from the git repository): `pip install --user -e .`, you need to do this only once, from your ISPy folder
* Compile all the extensions in-place: `python setup.py build_ext --inplace`, you need to do this each time a C/C++/Fortran source file is modified
* After making modifications, test the code by importing ISPy modules in a Python shell; your working directory does not need to be the same as the ISPy path (the ISPy module appears as if it was installed)
* Clean the source tree before comitting with `python setup.py clean`

### Packaging
* Packages providing data files (other than Python/Fortran/C/C++ source code) must list them in the `package_data` file located in their root folder; one entry per line, patterns allowed (see the `hello_py` package in the `examples` folder)
* Create a source package with `python setup.py sdist`, you will find the corresponding .tar.gz on the `dist` folder
* Create a binary package with `python setup.py bdist`, you will find the corresponding .tar.gz on the `dist` folder
* Making source and binary packages will automatically process C/C++ extensions with Cython
* The version number of the packages is either dev-chksum, where chksum stands for the first 7 digits of the git snapshot checksum, or the number version x.x or x.x.x, if the git snapshot is tagged with vx.x or vx.x.x

### Installing
A regular installation can be made either from the source package or from the binary package with `pip install ISPy-version.tar.gz` or `pip install ISPy-version.linux-x86_64.tar.gz`.

### Writing C/C++/Fortran extensions
* Check the examples in the `examples` folder
* When working from a git repository tree, C/C++ extensions will be automatically processed with Cython; you can use the `--nocython` option of `setup.py` to override this behaviour
* When working from a source tree without a `.git` folder, the packaging scripts will assume that C/C++ extensions have already been processed and Cython will not be invoked; you can override this behaviour with the `--cythonize` option of `setup.py`
* With the default behaviour, the end user does not need to have Cython installed in order to compile ISPy

### Updating the documentation - webpage
Right now this step is manual. Run in the terminal the commands written https://github.com/ISP-SST/ISPy/docs/compile to create the new html files and copy the content of build/html to the branch "gh-pages".
