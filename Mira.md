# User Guides for Argonne High Performance Computer

__1. Data Storage__  
__2. Check Project Name__  
__3. Example code__  
__4. Working Directory__  
__5. Interactive job__  
__6. Memory check__   
__7. Submitting job__  
__8. Working Directory__  
__9. HDF5__  
__10. ZLIB__  
__11. Compiler__  
__12. IBM Compiler__  
__13. Cmake__  
__14. Memory__  

### __1. Data Storage__  

### Disk Quota  
__a. Home Directory Quotas__

By default, each home directory is assigned a default of 100GB for Mira. The ALCF has provided a script for checking quotas. This script can be run at any time form any login nodes.

__$ /usr/local/bin/myquota__  

__b. Project Directory Quotas__  

__$ /usr/local/bin/myprojectquotas__    
 
### __2. Check Project Name__

To see which projects you are a member of: 
__$ projects__

### __3. Example code__  

There are some examples in this directory:  
__$ /soft/cobalt/examples__  


### __4. Working Directory__  

__$ /projects/duanl/__   


### __5. Interactive job__  

__$ qsub -A duanl --interactive -t 60 -n 512__   

__$ qsub -A duanl --interactive -t 60 -n 512__   --env XLFRTEOPTS=ufmt_littleendian=unit_number  

__$ runjob --block $COBALT_PARTNAME --np 512 -p 1 : curvdns__   

By default, runjob will use the entire block it is given and it will default to 1 rank per node. You can specify the number of ranks per node with -p and the number of total ranks with --np. 




__$ qstat -u username__

### __6. Memory check__ 

__$ ulimit -a__  

### __7. Submitting jobs__  
a) 
__qsub -n 512 --mode c2 -t 01:00:00 -A duanl --env XLFRTEOPTS=ufmt_littleendian=10-90 ./curvdns__ (submit job using 512 nodes -- 1024 cores)   

To run 200 MPI processes on 200 nodes for 30 minutes, you could submit the following:  

__$ qsub -A duanl -t 30 -n 200 --proccount 200 --mode c1 curvdns__  

   
b) 
__Submitting a Script Job__  

__$ qsub -A duanl -t 60 -n 512 --mode script__  

The script must include the runjob command to run the executable on the compute nodes:

#!/bin/sh
echo "Starting Cobalt job script"  
runjob --np 8192 -p 16 --block $COBALT_PARTNAME --verbose=INFO : curvdns  


### __8. Working Directory__  

__$ /projects/duanl__  

### __9. HDF5__  

/soft/libraries/hdf5/1.8.10/cnk-xl/current   

Version: 1.8.10  

Dependencies: ZLIB library.  

### __10. ZLIB__  

/soft/libraries/alcf/current/{xl,gcc}/ZLIB  

General purpose data compression library.  

Version: 1.2.7  


### __11. Compiler__  

Selecting MPI Wrapper Scripts  
The default user environment does not provide a set of MPI compiler wrappers. A wrapper may be selected by using the appropriate SoftEnv key from the following list:  

+mpiwrapper-gcc  
+mpiwrapper-gcc.legacy  
+mpiwrapper-xl  
+mpiwrapper-xl.legacy  
+mpiwrapper-xl.legacy.ndebug  
+mpiwrapper-xl.debug  


a. The standard versions uses find grained locking within MPI.  
b. The legacy versions uses coarse grained locking within MPI.  
Which version is better for performance will depend on the particular application. The other main factor is choosing between GNU gcc and IBM XL compilers.  

#### Wrapper Command Names  

Each wrapper set contains the following set of wrappers:  
mpixlc, mpixlcxx, mpixlf77, mpixlf90, mpixlf95, mpixlf2003  
mpidlc_r, mpixlcxx_r, mpixlf77_r, mpixlf90_r, mpixlf95_r, mpixlf2003_r 
 
mpicc, mpicxx or mpixc++, mpif77, mpif90 (GNU compilers if 'gcc' wrappers set is selected otherwise these call XL compilers if an XL wrapper is selected.)  



### __12. IBM Compiler__    

http://www-01.ibm.com/support/knowledgecenter/SSAT4T_11.1.0/com.ibm.compilers.linux.doc/welcome.htm  

### __13. Cmake__  

1). In file ~/.soft, add   
```sh  
+mpiwrapper-xl
+cmake
```

2). In file ~/.bashrc, add  
```sh  
. /home/rjkrat/.hdf5_settings
```  
The file .hdf5_settings has the following information:  
```sh  
#! /bin/bash
export HDF5_USE_STATIC_LIBRARIES=true
export HDF5_PREFER_PARALLEL=true
export NO_DYNAMIC=1
export HDF5_ROOT=/soft/libraries/hdf5/current/cnk-xl/current
```  
3) Compile the code as following:  
```sh  
FC=mpixlf90 cmake ..  
cmake -D CMAKE_BUILD_TYPE=RELEASE -D_enable_lustre=OFF ..   
make  
```

### __14. Memory__  
   
compile the file fortran_memory.c use the following command:  
```sh 
mpicc -std=gnu99 -c -g -O0 -Wall fortran_memory.c
```

add fortran_memory.o in the compile line:  
```sh 
mpif90 -o fortran_memory fortran_memory.f90 fortran_memory.o
```