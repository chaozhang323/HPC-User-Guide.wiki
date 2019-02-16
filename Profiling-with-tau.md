# Profiling with TAU

There are two modes to TAU, tooled and untooled. Running an untooled program is exceeding simple, but also slightly restrictive. Running a tooled program will give the user more control over how the program is run, but has more overhead when running. Either way, TAU can be used to perform profiling analysis on a function/subroutine level using TAUs analysis tools pprof, a light weight parser, or paraprof, an interactive GUI.  

## Overview

TAU is a environment controlled application, meaning its behaviour is controlled by environment variables set by the user/system. For an untooled application this will only be runtime variables. But TAU also has a collection of compile time variables that are used for tooling. More on these later.

### Compiling

#### With Tooling

```shell
# Use the mpi tau makefile
# This Makefile is specific to Bluewaters, there should be a script made for each system to set up these 
# options correctly for our purposes
export TAU_MAKEFILE=/sw/xe/tau/2.24.1/cle5.2_intel4.8.2/craycnl/lib/Makefile.tau-intel-mpi-pdt

# This should be correct in general
export FC=tau_f90.sh

# The only optional option here is the "optVerbose" option
# optNoRevert:    will kill the build if there is an error
# optCompInst:   will automatically link the TAU_MAKEFILE
# optVerbose:       will give verbose compile information
# optPreProcess: is needed for the t3pio and RNG options
export TAU_OPTIONS="-optNoRevert -optCompInst -optVerbose -optPreProcess"
```

These parameters can also be set up using the env_tools `init_tau_env` routine.

With these options set, it is just a matter of going through the steps to build with CMake. 

CMake has the option `_enable_tau` which will verify the environment is set up correctly to run a TAU profile. If the environment is not set up the build will fail and give a reason why.

#### Without Tooling

This will be done as normal. For additional information it may be needed to turn on debugging symbols with the `-g` flag. This is done my setting the `CMAKE_Build_TYPE=PROF`
****This build is not available yet in the cmake. This should be added soon.

or 

If using a Makefile, compile with full optimization and the `-g` by manually updating the Makefile flags.

## BlueWaters Specific

### Modules

Load the TAU module, the default one works fine. You will also have to unload CUDA tools, these are automatically loaded and will break the build at linktime.

```shell
$ module load tau; module unload cudatoolkit
```

This will load the TAU module as well as set up the required parameters to build with TAU tooling.

### Submitting the job

```shell
#!/bin/bash
## PBS Header information
# ...

cd $PBS_O_WORKDIR

# To add certain modules that you do not have added via ~/.modules
. /opt/modules/default/init/bash # NEEDED to add module commands to shell

# Set up project environment as usual
 module swap PrgEnv-cray/5.2.82 PrgEnv-intel/5.2.82
module load cray-hdf5-parallel/1.8.16

# Load the TAU package
module load tau

## Set TAU runtime variables

# This will run an untooled (so normally compiled) executable. 
# aprun -n 9600 tau_exec -T mpi ./curvdns > dns.out

# This will run a tooled executable
# aprun -n 9600 ./curvdns > dns.out
```