# CMake Build System
Official Documentation can be found here.
https://cmake.org/cmake/help/v3.2/index.html
## System Requirements

CMake version >= 3.1

* For CRAY systems the environment variable HDF5_ROOT and/or HDF5_DIR should both be defined, this should already be done for most CRAY systems

## How to build using cmake system

* Go to top level source directory for the DNS code, not the src folder but one up from that. There should be a CMakeLists.txt file there.
* Make a new directory called build or build_<build name>. For example

```sh
$ mkdir build_defaults
```
* Enter the build directory

```sh
$ cd build_defaults
```
* Type the following

```sh
$ # FC=<fortran compiler name> cmake <options> ..
$ # For the default leave options blank
$ # More on options later
$ FC=mpif90 cmake <path_to_CMakeLists.txt_file> # (in this example it would be .. for one directory up from build_defaults)
$ make
```
* The project should then build with the default options!

## Options

There are many different options that may be specified with CMake, but for now there are only two that need be considered for this project. The first is a user defined option. The second is Build Types. Build types are to be used only if there is a good reason to have a specific system specific parameters, where as options are a flexible option that have more variability on a single system. 

To check which options are set one can either `tee` results of the original cmake run to a file `cmake <options> <CMakeLists_path> | tee cmake_options.log` or by rerunning the cmake command with `-LA` flags ie. `cmake -L[A][H] <CMakeLists_path>` where A is for advanced and H is for help.

#### User Defined Options

Options are specified prior to the path to the top level CMakelist.txt file. The format for options follows a `-D_enable_<option>=[on|off]` syntax.

Options include:

- Parallel
   * openmp (default off) 
- IO options:
    * t3pio (default off)
    * lustre (default on)
- Random Number Generator options (only one may be specified. Listed in order of priority):
    * sprng 
        * Scalable Parallel Random Number Generators made available by Florida State University at: http://www.sprng.org/
    * r123
          * Random123 library, a counter based RNG made available by D E Shaw Research at :  http://www.deshawresearch.com/resources_random123.html
    * frng (default)
         * System built-in
- Profilers
    * tau (default off)
    * darshan (default off)

So for an example, build a target that uses both the t3pio library and lustre file system API and the default RNG.
```shell
$ cmake -D_enable_t3pio=ON -D_enable_lustre=ON ..
```

or if the RNG is sprng (by priority)

```shell
$ cmake -D_enable_t3pio=ON -D_enable_lustre=ON -D_enable_sprng=ON -D_enable_r123=ON ..
```

If it was really desired to use the Random123 library then specify only that library

 ```shell
$ cmake -D_enable_t3pio=ON -D_enable_lustre=ON -D_enable_r123=ON ..
```
##### Adding a User Defined Option

These options are created using this  syntax:

`option(<option_variable> "help string describing option" [initial value])` 

For more detail reference the CMake documentation -> https://cmake.org/cmake/help/v3.2/command/option.html?highlight=option

An example of how options are set up for this project. Notice that the CMake variable begins with an underscore `_enable` for a boolean type option. For other options the naming should still begin with an underscore `_` unless CMake has another convention established, for example a library path should be specified with `<Library_Name>_HOME` or `<Library_Name>_ROOT` and no preceding underscore `_`. The include and lib paths are then appended to the HOME or ROOT path inside of the CMake script. 

```cmake
# Enable/Disable lustre file system
option ( _enable_lustre "enable lustre file system" ON )
if ( ${_enable_lustre} )
  set (_other_libs ${_other_libs} "lustreapi")
endif ( )
``` 

Here the variable `_enable_lustre` is set ON/OFF and then flags are added to the local CMake variables effected by the flag being turned on. In this case the lustreapi library will be linked along the any other libraries added to the `_other_libs` variable.

The T3PIO is set up using an environment variable, T3PIO_ROOT, set for a system. This will be specified in a `.bashrc` file once and then the linking of the library will be handled by the `_enable_t3pio` option. For now this is `OFF` by default so it must be turned on by specifying the option. If this behaviour is not desired the OFF option may be set to ON by default. Note though that a change in the CMakeLists.txt file will effect all systems, so if for one system it is desired to have it on all the time then simply make an alias for the cmake command in your `.bashrc` file `alias cmaket='cmake -D_enable_t3pio=ON'` and then instead of typing `cmake <options> <path_to_CMakeLists.txt>` you would type `cmaket <options> <path_to_CMakeLists.txt>`.

```cmake
# Enable/Disable the usage of the T3PIO library
option(_enable_t3pio "enable t3pio" OFF)
if ( ${_enable_t3pio} )
  # find_package(T3PIO REQUIRED)
  if ( $ENV{T3PIO_ROOT})
    set(_other_libs ${_other_libs} "$ENV{T3PIO_ROOT}/lib/t3pio_fortran.a")
    set(_other_libs ${_other_inc} "$ENV{T3PIO_ROOT}/include")
    add_definitions ( -DT3PIO )
  else()
    message ( WARNING "T3PIO enabled but no T3PIO_ROOT directory found...")
  endif()
endif ( )
```

More examples are in the CMakeLists.txt file in the top directory of the project.

#### Build Targets

Some machines may have flags that are specialized for their architectures and a given compiler, in this situation a new build target can be made by adding a CMAKE_Fortran_FLAGS_<BUILD_TYPE> option. This option would be specified in the Compiler section of the `CMakeLists.txt` file.  Currently there are only options for a `DEBUG` and `RELEASE` build, but new targets such as `PLEIADES` or `BLUEWATER` may be added if it is found that there are additional flags that are better suited for those machines and not others. But in most cases it is likely that flags will be specific to a compiler not a system. A new option to specify custom flags for testing purposes may also be added for flexibility. 

```cmake
################################################################################
##                                Compiler
################################################################################

# Determine Compiler and Set Compiler Flags
if ( ${CMAKE_Fortran_COMPILER_ID} MATCHES "GNU")
  message ( STATUS "Setting GNU Compiler Flags" )
  set ( _common_flags "${_common_flags} -ffree-line-length-none -cpp" )
  set (CMAKE_Fortran_FLAGS_RELEASE "-O3 ${_common_flags}" )
  set (CMAKE_Fortran_FLAGS_DEBUG   "-O0 -g ${_common_flags}" )

elseif ( ${CMAKE_Fortran_COMPILER_ID} MATCHES "Intel")
  message ( STATUS "Setting Intel Compiler Flags"  )
#  set (_common_flags "-r8 -warn noalign -traceback -cpp -axAVX -xSSE4.1 -zero -DINTEL_BUILD" )
  set ( _common_flags "${_common_flags} -cpp -r8 -zero -no-ipo " )
  set (CMAKE_Fortran_FLAGS_RELEASE "-O3 ${_common_flags}" )
  set (CMAKE_Fortran_FLAGS_DEBUG   "-O0 -g -debug all -traceback -check all,noarg_temp_created -check nobound ${_common_flags}" )
  # A specialized build target for PLEIADES systems 
  set ( CMAKE_Fortran_FLAGS_PLEIADES "-fast ${_common_flags}" )

elseif ( ${CMAKE_Fortran_COMPILER_ID} MATCHES "XL")
  message ( STATUS "Setting XL Compiler Flags" )
  set (_common_flags "${_common_flags} -WF,-qfpp=comment:linecont -WF,-qppsuborigarg -qnostaticlink ")
  set (CMAKE_Fortran_FLAGS_RELEASE "-O3 ${_common_flags}")
  set (CMAKE_Fortran_FLAGS_DEBUG "-O0 -g ${_common_flags}")

elseif ( ${CMAKE_Fortran_COMPILER_ID} MATCHES "Cray" )
  message ( STATUS "Setting Cray Compiler Flags" )
  set ( _common_flags "-s real64 -f free -h zero -e F" )
  set ( CMAKE_Fortran_FLAGS_RELEASE "-O3 ${_common_flags}" )
  set ( CMAKE_Fortran_FLAGS_DEBUG "-O0 -g ${_common_flags}" )

else ( )
  message ( STATUS "CMAKE_Fortran_COMPILER full path: " ${CMAKE_Fortran_COMPILER} )
  message ( STATUS "Fortran compiler: " ${Fortran_COMPILER_NAME} ${CMAKE_Fortran_COMPILER_ID} )
  message ( SEND_ERROR "The specified compiler is not recognized!" )

endif ( )
```

## Editing the Cache

CMake provides some rich utilities that are available on some systems. In particular there is a make target called edit_cache that can be used to update certain options on the fly. It is also useful for seeing which options were used for a particular build.

```shell
$  # Assuming that mkdir build && cd build  && cmake ..
$ make edit_cache # A screen will pop up! 
```
[cmake_edit_cache](/uploads/9cd1b76031df34eb4c45acd3d4900692/cmake_edit_cache.png)

In this screen the options can be edited and the corresponding build environment will be modified to match the changes. Once complete one and re-run make and the project will build with the new settings.
