Welcome to the AC_tools wiki!

Here we keep some more detailed explanations of AC_tools' functionality, examples and rules for content.

The module is currently being updated to use cartopy and have more routines to use [the new NetCDF diagnostics from GEOS-Chem](http://wiki.seas.harvard.edu/geos-chem/index.php/Guide_to_GEOS-Chem_History_diagnostics) 
http://wiki.seas.harvard.edu/geos-chem/index.php/Guide_to_GEOS-Chem_History_diagnostics. Similarly vestigial python 2 back-compatibility and functions using basemap are being removed.  Please feel free to comment, edit, contribute, or point out any issues.  

## Use

**AC_Tools** is currently only installable from source. To do this, you
can either clone the source directory and manually install::

    $ git clone https://github.com/tsherwen/AC_tools.git
    $ cd AC_tools
    $ python setup.py install

or, you can install via pip directly from git::

    $ pip install git+https://github.com/tsherwen/AC_tools.git

## Develop / contribute

To develop or contribute, you can install the package as above but in develop mode as below. 

    $ git clone --recursive https://github.com/tsherwen/AC_tools.git

    $ cd AC_tools

    $ python setup.py develop    

You can then create a local branch and make changes. [Pull requests are welcome](https://github.com/tsherwen/AC_tools/pulls). 

    $ git checkout -B my_branch 

and pull any updates from github and then add them on to your local branch. 

    $ git checkout master
    $ git submodule update --recursive
    $ git rebase my_branch


## Setup and requirements

AC_tools uses a variety of python packages that are easy to install via distributions such as Anaconda and Enthought. Available here: https://www.continuum.io/downloads

Additionally NetCDF4, iris, basemap and pyhdf are required. These can also be obtained via anaconda (e.g. using the command "conda install netcdf4" )

The code uses Benoit Bovy's PyGChem code to convert GEOSChem output files (ctm.bpch) to NetCDF. This code is available via GitHub (https://github.com/benbovy/PyGChem/) and easy to install as described in links below.

Overview of PyGChem: http://nbviewer.jupyter.org/github/benbovy/PyGChem_examples/blob/master/Index.ipynb
Installation guide: http://nbviewer.jupyter.org/github/benbovy/PyGChem_examples/blob/master/Installation.ipynb
