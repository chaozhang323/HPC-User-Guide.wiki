[Home](home)

Token Activation:  https://otp.ncsa.illinois.edu  

Blue Waters Portal:  https://bluewaters.ncsa.illinois.edu  

Blue Waters Login Node:  h2ologin.ncsa.illinois.edu  

### 1). __Login Node__   

```sh
$ ssh userID@h2ologin.ncsa.illinois.edu  
``` 

of if it is desired to shorten the command one can create an alias in the `~/.bashrc` file

```sh
...
alias bluewater='ssh -X userID@bw.ncsa.illinois.edu'
```

and then used by

```sh
$ bluewater
```

remember the -X or this won't work as expected.

### 2). __Example Scripts__  

Example scripts are located in /sw/userdoc/samplescripts/  

```sh  
#!/bin/bash
#PBS -l nodes=2:ppn=32
#PBS -l walltime=00:30:00
#PBS -N testjob

. /opt/modules/default/init/bash
module swap PrgEnv-cray PrgEnv-gnu

cd $PBS_O_WORKDIR

aprun -n 64 ./app.exe < input.dat > output.out

```
### 3). __Data Storage__  

Blue Waters will provide three different file systems built with the Lustre file system technology.

The three file systems are provided to the users as follows:  
```sh
/u – storage for home directories  
/projects – storage for project home directories  
/scratch – high performance, high capacity transient storage for applications  
 ```

project directory  
```sh
/projects/sciteam/bagn  
```  

### 4). __Storage__  

<table class="tighttable" align="left" border="1" cellpadding="1" cellspacing="1" height="400" width="630"> <thead> <tr> <th scope="col"> <p> storage system</p> <p> type &amp; name</p> </th> <th scope="col"> <p> &nbsp;</p> <p> block quota, default file quota (inodes)</p> </th> <th scope="col"> <p> quota</p> <p> type</p> </th> <th scope="col"> <p> purged</p> </th> <th scope="col"> sample pathname</th> <th scope="col"> <p> Globus</p> <p> Endpoint</p> </th> </tr> </thead> <tbody> <tr> <td> Lustre Home</td> <td> 1 TB, 5 M files</td> <td> user</td> <td> no</td> <td> <p> /u/sciteam/&lt;myusername&gt;</p> <p> (from command line OR Globus)</p> </td> <td> ncsa#BlueWaters</td> </tr> <tr> <td> Lustre Projects</td> <td> 5 TB, 25 M files</td> <td> group</td> <td> no</td> <td> <p> /projects/sciteam/&lt;groupcode&gt;</p> <p> (from command line OR Globus)</p> </td> <td> ncsa#BlueWaters</td> </tr> <tr> <td> Lustre Scratch</td> <td> 500 TB, 50 M files</td> <td> group</td> <td> <p> yes</p> <p> <span style="font-size: 11px; letter-spacing: 0.4px;">30 days</span></p> </td> <td> <p> /scratch/sciteam/&lt;myusername&gt;</p> <p> (from command line OR Globus)</p> </td> <td> ncsa#BlueWaters</td> </tr> <tr> <td colspan="6"> <u><em><strong>-------------------------------------------------------------------------------------------------------------<u><em><strong>-----------------</strong></em></u></strong></em></u></td> </tr> <tr> <td> <p> Nearline Home</p> <p> (tape mass store)</p> </td> <td> 5 TB</td> <td> user</td> <td> no</td> <td> <p> /~/</p> <p> (only from Globus)</p> </td> <td> ncsa#Nearline</td> </tr> <tr> <td> <p> Nearline Projects</p> <p> (tape mass store)</p> </td> <td> 50 TB</td> <td> group</td> <td> no</td> <td> <p> /projects/sciteam/&lt;groupcode&gt;</p> <p> (only from Globus)</p> </td> <td> ncsa#Nearline</td> </tr> </tbody> </table>




### 5). __Interactive Job__  

```sh  
qsub -I -l nodes=2:ppn=32:xe -l walltime=01:00:00  
```

### 6). __Large Memory node__  

1. We have a few high memory nodes with 128 GB each. You need to add either -l feature=xehimem or -l feature=xkhimem, depending on the node type you need, either to your qsub command or batch script. Please note that turnaround times for these nodes right now are likely to be quite high, particularly if you need more than 1 or 2 nodes.



### 7) __Job Dependencies__  
PBS job dependencies allow users to set execution order for their queued jobs to run.  Dependencies are set with the -W option using the syntax:    
```sh
-W depend=<dependency type>: <JobID list>  
#PBS -W depend=afterany: <JobID>
``` 

### 8) __quota__  

use the following  command to check the usage of the data
```sh  
quota  
```

### 9) __Intel  Compiler__  

NCSA recommends: -fast -vec-report -no-ipo  

### 10) __Batch__    

Batch and Scheduler configuration.  
  Queues:  normal (default), high, low, debug  
  Features:  "xe" (default), "xk", "x" (xe or xk non-specific)  
             "xehimem" (128GB mem), "xkhimem" (64GB mem)  
  30 min default wall time,   
  -lnodes=X:ppn=Y syntax supported.  

### 11) __CMake and Building__

In order to satisfy a linking issue the environment variable NO_DYNAMIC should be set to 1 prior to building. This can be done in the bashrc file for ease.  
```sh  
export NO_DYNAMIC=1
``` 

### 12) __IO Considerations__

lfs setstripe -c 4 /path_to_largefiledir/

keep the default striping of 1, or use no more than 4 for large file support. lfs setstripe on a directory will cause new files and directories under it to inherit the striping.
