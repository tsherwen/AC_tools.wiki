# ctm.bpch files
GEOS-Chem outputs binary files containing diagnostics information called ctm.bpch files to the run directory. We analyse this output using a python package called PyGChem, which is installed on earth0. A basic set of tools using PyGChem to make basic plots/do analysis are available through another package on GITHub here (AC_tools/Scripts). 

To start analysing ctm.bpch output using the scripts here just take the the two steps below.

(1) Download the code from the GitHub repository ( if you are new to GIT, it is probably worth reading this guide: https://git-scm.com/book/en/v2/Getting-Started-Git-Basics )

git clone --recursive https://github.com/tsherwen/MChem_tools.git

(2) Run a python script to plot output in the MChem_tools directory
python Basic_GEOSChem_bpch_plotter.py "run directory of containing ctm.bpch files to analyse"

# NetCDF files
This programme uses a python script called bpch2netCDF.py  to convert the ctm.bpch files to a NetCDF named "ctm.nc". This is done to allow for allow for opening of only parts of file to save time/memory, that is not possible with ctm.bpch format. This allow allows for use of numerous packages developed to work with NetCDF files ( e.g. ncdump, panopoly, ...)

e.g. to show headers within NetCDF file type
ncdump -h ctm.nc

# Using AC_tools to build new programmes
In the directory that contains the AC_tools folder you can now write programmes that use the functions in MChem_tools to do more custom analysis. You just need to import the MChem_tools module contents in your python script as below.

e.g. like the pseudo code script below
import AC_tools as AC

wd = "run directory of containing ctm.bpch files to analyse"

setup variables 
list_of_species =  ['NO', 'O3', 'PAN', 'CO', 'ALK4']

convert to Iris Cube form 
list_of_species = ['IJ_AVG_S__'+i for i in list_of_species ]

this will return data as a 5D array ( species, lon, lat, alt, time)
data = AC.get_GC_output( wd, vars=list_of_species )

The programmes/functions in AC_tools are by no means exhaustive and are merely examples for methods to analyse ctm.bpch output. There are several other tools within AC_tools that may be of use, including a programme to 2D map videos (animate_array.py).

# Using PyGChem directly
To use PyGChem directly there is detailed support documentation here: http://nbviewer.jupyter.org/github/benbovy/PyGChem_examples/blob/master/Index.ipynb. This documentation includes ipython workbooks explaining how to use PyGChem to work with datasets ( aka standard GEOS-Chem ctm.bpch output ) and emissions ( aka standard GEOS-Chem HEMCO output).

If you wish to use PyGChem on your own computer as well earth0, there is a installation guide here: http://nbviewer.jupyter.org/github/benbovy/PyGChem_examples/blob/master/Installation.ipynb.
