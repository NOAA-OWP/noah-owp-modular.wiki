# Modular NOAH-MP Tutorial

Modular NOAH-MP presently requires only one external library, [NetCDF](https://www.unidata.ucar.edu/software/netcdf/), and a Fortran compiler.  You can install NetCDF using the link or through a package manager such as [Brew](https://brew.sh/). This tutorial example uses one of the pgi compilers, pgf90, for the Fortran compiler and walks through the 'full' noah-mp-modular module. Notes on other modules are discussed in the [Additional Modules](#additional-modules) section.

The first step is to clone the repository using the `git clone` command.  Next, set up a configuration file.  There are currently 4 build options in the `config` directory:

* `user_build_options.cheynne`: Cheyenne supercomputer
* `user_build_options.pgf90.linux`: Linux with pgf90 compiler, NetCDF installed via source (usr/local)
* `user_build_options.macros.gfortran`: MacOS with gfortran compiler, NetCDF installed via source (opt/local)
* `user_build_options.bigsur.gfortran`: MacOS Big Sur with gfortran compiler, NetCDF installed via Brew

If your system does not match one of the above options, you'll need to edit one of the files or create your own. If you create your own, you'll need to add another option to the `configure` Perl script (noah-mp-modular/modules/full/configure).

Once you have a user_build_options set, go to your terminal and run the following command from the `full` directory (noah-mp-modular/modules/full/):

```
./configure
```

This will run the configure Perl script which will bring up a series of options.  Enter the number that corresponds to the build option for your environment.  The `user_build_options` file in the `full` directory should now match the configuration chosen when you ran the `configure` script.  

Load the appropriate modules (NetCDF and Fortran compiler).  Note that this tutorial uses the pgi compiler pgf90. Change the second command to match your compiler, as needed:

```
module load netcdf
module load pgi
```

Next, compile and link the model from the `full` directory using the `make` command:

```
make
```

This will create `noahmp_refac.exe` in the `run` directory (noah-mp-modular/modules/full/run).

After the model is finished compiling and linking, navigate to the `run` directory and run the model:

```
cd run/
./noahmp_refac.exe
```

You can examine model output in the `output.nc` file.  This requires [Panoply](https://www.giss.nasa.gov/tools/panoply/) or another NetCDF viewer.

To reset, use the `make clean` command.  This will allow you to compile the code again with a new configuration.

# Additional Modules
## NOAH-MP: `modules/surface`
The surface module runs using the same steps above with the `full` directory changed to `surface` where it appears.

## NOAH-MP: `modules/surface_bmi`
The surface_bmi module runs using the same steps above with two exceptions:
1. the `full` directory should be changed to `surface_bmi` directory where it appears, and
2. the line containing `./noahmp_refac.exe` should be changed to include the `namelist.input` file as follows `./noahmp_refac.exe namelist.input`