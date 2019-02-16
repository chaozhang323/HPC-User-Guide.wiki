# Profling IO with Darshan

## Bluewaters

### Compiling

In order to compile with darshan the darshan module must be loaded. Bluewaters loads this module by default, so unless your bashrc file loads a different profiling tool this should be taken care of already.

If you are unsure, simply run the `module list` command to check your loaded modules.

Once this module is loaded, compile using the Bluewaters wrapped compilers cc, CC, and ftn for C, C++, and Fortran files respectively.

Compiling with cmake, 
```shell
FC=ftn cmake -D CMAKE_BUILD_TYPE=RELEASE -D_enable_darshan=ON ..
```
### Running

Running the code is the same as usual, except now a pbs directive needs to be added to the header of the run.pbs script (generic resource request). 

ie. 
```shell
...
#PBS -l gres=darshan
...
module load darshan

aprun -n <number of process> ./curvdns > dns.out
``` 

## Interpretting Results

After a run there should be a file with a name similar too `<USERNAME>_<BINARY_NAME>_<JOB_ID>_<DATE>_<UNIQUE_ID>_<TIMING>.darshan.gz`. This file contains the profile data for the program run. Lets refer to this file as `data.darshan.gz` from now on.


There are two main types of reports readily available with darshan. The first is a shorter general summary of the coarse IO performance. The second is a by file report that gives a finer grain look at what each file cost to read/write.

#### General Summary

The get these results from a run use the the `darshan-job-summary.pl` tool. 

```shell
$ darshan-job-summary.pl data.darshan.gz --output darshan.pdf
```

This will then generate a PDF file named "darshan.pdf" with graphics and tables explaining the results.

#### File Summary

The available tool for a by file summary is `darshan-summary-per-file.sh`. 

```shell
$ darshan-summary-per-file.sh data.darshan.gz
```

This will generate a PDF for each file that was written to or read from by the program. This can be useful for finding more specific bottle necks.

### darshan-parser

This will do a data dump into a human readable text file from the `data.darshan.gz` file. This is not as pretty as the other two, but it provides all of the information collected by the profiling tool.

```shell
$ darshan-parser data.darshan.gz > darshan_output_file.txt
```

While this is more verbose, it does require a little more time to look through and understand.

[TODO: Add section on reading results]