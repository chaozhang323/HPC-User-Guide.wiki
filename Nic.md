Page 1. Nic-Cluster User Guide    
 Page 2. Copper User Guide  
 Page 3. Mira/Cetus User Guide   
 Page 4. Blue Water  
[Bluewaters](Blue-water)
## High Performance Computing at Missouri S&T Quickstart Guide

__This guide will help you get an account, login, and run your first job on the cluster at Missouri S&T__ 

__1.  Requesting an Account__  
__2.  Logging in to $HOME__  
__3.  Copy code(s) and data to login node__  
__4.  Log in to $HOME directory__   
__5.  Request an interactive job__  
__6.  Create a batch script__  
__7.  Submitting your job(s)__  
__8.  Checking the Status of your job__  
__9.  Some command for checking the detail information of the job__  
__10.  cd to $WORK directory__   
__11.  Setup for .bashrc file__    
__12. Passwordless Logins__    
__13. Monitor the status of the Login node__  
__14. Mount $WORK on nic-cluster (/share/duan) to local workstation__  
__15. Instruction for using HDF5__  
__16. Change File Property__  
__17. How to Use HDFView On NIC__  
__18. Lustre File System__  
__19. HDF5 problem__  
__20. error solution__  
__21. HPCToolKit__  
__22. cmake__   
__23. LD_LIBRARY_PATH__  

### 1). __Requesting an account__

  Request an account by submitting a helpdesk ticket at __help.mst.edu__. You may also have your advisor open a ticket to request an account on a research cluster dedicated to the department.

### 2). __Logging in to $HOME__

Using a terminal program (eg, Putty, secure shell, ssh for a terminal) connect to the host  
```sh  
$ ssh joeminer@nic-cluster.mst.edu 
``` 
using your Missouri S&T SSO ID and password. 

### 3). __Copy codes(s) and data to login node__  
```sh  
$ scp filename joeminer@nic-cluster.mst.edu:~        ! copy file to the home directory
$ rsync -avz filename joeminer@nic-cluster.mst.edu:~ 
```  
```sh  
$ scp -r foldername joeminer@nic-cluster.mst.edu:~   ! copy the folder to the home directory
```  

### 4). __Log in to compute node__

You can log in any one of four nodes by just use the __ssh__ command.

The five nodes are listed below.  

| Node Name          | cpu | Memory |   
|--------------------|-----|--------|
|duan-18-0.local     | 48  | 256G   | 
|duan-18-1.local     | 48  | 256G   |  
|duan-18-2.local     | 48  | 256G   |  
|duan-18-3.local     | 48  | 256G   |  
|duannas-18-0.local  |  4  |  4G    |


### 5). __Request an interactive job__ 

If you want to use more than one node, you can type the following command:  
```sh 
$ qsub -I -V -l nodes=2:ppn=48 -l walltime=24:00:00 -q duan_cpu@nic-cluster.mst.edu  
``` 
> (reserve 2 nodes (96 CPUs) running for 1 day) ( __please don't use this if just do some simple cases__ )
 

__$ qsub -I -V -l nodes=1:ppn=48 -l walltime=12:00:00 -q duan_cpu@nic-cluster.mst.edu__  

__$ qsub -I -V -l nodes=1:ppn=48 -l walltime=06:00:00 -q duan_cpu@nic-cluster.mst.edu__   

__$ qsub -I -V -l nodes=1:ppn=1 -l walltime=12:00:00 -q duan_cpu@nic-cluster.mst.edu__  

__$ qsub -I -V -l nodes=1:ppn=1 -l walltime=06:00:00 -q duan_cpu@nic-cluster.mst.edu__

__$ qsub -I -V -l nodes=1:ppn=48 -l walltime=48:00:00 -q duan_cpu@nic-cluster.mst.edu__  

__Reserve public nodes__   
__$ qsub -I -V -l nodes=2:ppn=24 -l walltime=12:00:00 -q @nic-cluster.mst.edu__   

__$ qsub -I -V -l nodes=1:ppn=24 -l walltime=48:00:00 -q @nic-cluster.mst.edu__   

__$ qsub -I -V -l nodes=1:ppn=12 -l walltime=6:00:00 -q @nic-cluster.mst.edu__ 

__$ qsub -I -V -l nodes=1:ppn=12 -l walltime=48:00:00 -q @nic-cluster.mst.edu__ 


### 6). __Creating a batch script__

> Create a text file that you will use to submit your job. You can upload this as in step 3 or create in place in the terminal with a text editor. Here is a quick sample batch script for running a single job with a default resource allocation of 96 cpu core running for 1 day. A sample of the batch script "runpbs.sh" is   

```sh  
#PBS -N DNSMST_M14  
#PBS -q duan_cpu@nic-cluster.mst.edu  
#PBS -l nodes=2:ppn=48   
#PBS -l walltime=01:00:00    
#PBS -m abe  
#PBS -M joeminer@mst.edu  
#PBS -j oe  
#PBS -V  
cd $PBS_O_WORKDIR  

module load intel/intel-12 openmpi/intel-12

mpirun -np 96 ./curvdns > dns.out
``` 

The directory for HDF5: __/share/duan/czb58/Package/HDF5__   

__$ export LD_LIBRARY_PATH=/share/apps/hdf5-mpich2-i12/lib__         

 
### 7). __Submitting you job__

Assuming you saved the above batch script to job.txt in your home directory you can submit the job with qsub like this:  
```sh 
$ qsub runpbs.sh  
``` 
You will see the job ID for the job you just submitted and will receive an email when the job starts, when it ends, and if it should fail for any reason. See a video tutorial [here]( http://hpc.mst.edu/videotutorials/writingajobfile/)

### 8). __Checking the status of your job__

You can check the status of your job in the queue using the qstat or showq commands which each give the same information about the job in a slightly different format.

For example, the job ID is 123456  
```sh 
$ qstat 123456  
$ showq 123456  
``` 
You can also look at detailed information about your job using the checkjob command.  
```sh 
$ checkjob 123456  
``` 
You can delete the job with the following command.  
```sh 
$ qdel 123456  
``` 
### 9). __Some command for checking the detail information of the job__   
```sh 
$ qstat | grep duan  
``` 
It will show the job ID, job name and User_name.   
```sh 
$ showres -n | grep duan 
``` 
It will show the detail information about each compute node.   
```sh  
$ qstat -q duan_cpu  
``` 
### 10). __cd to $WORK directory__  
```sh 
$ cd $WORK  
``` 
The full path for the __$WORK__ directory in __nic-cluster__ is __/share/duan/joeminer__ 
    

### 11). __Setup for .bashrc file__  
 
Edit the file __bashrc__ with the following command.  
```sh 
$ vi ~/.bashrc    
```
Add the following line in the file __.bashrc__   

```sh 
module load intel/intel-12 openmpi/intel-12  
``` 
Sometimes it may have errors when you submit the job after you change the __.bashrc__ file. If that happens, you should try to follow this procedure.  
```sh 
$ module load modulename   
$ savemodules  
``` 
> The compute nodes do not understand module load in login scripts because the module command is an alias that does not get set by the starting of interactive jobs.  Once you are at the prompt you can load and unload modules, but it does not work in .bashrc scripts.   

### 12). __Passwordless Logins__  

> Passwordless login can be very helpful when transferring data to and from __nic-cluster__. To enable passwordless login, copy your public key from your computer to __nic-cluster__. For example, on the client system from which you wish to connect to __nic-cluster__ e.g., __R11duanl.managed.mst.edu:  

a. cd to the __.ssh__ directory  
```sh 
$ cd ~/.ssh  
``` 
b. If the public keys don't already exist, create one  
```sh 
$ ssh-keygen -t rsa  
``` 
c. Append the public key to your __authorized_keys__ file  
```sh 
$ cat id_rsa.pub >> authorized_keys  
``` 
d. Finally, copy the __authorized_keys__ file to __nic-cluster__. This will overwrite any current copy of __authorized_keys__ on __nic-cluster__.  
```sh 
$ scp authorized_keys username@nic-cluster.mst.edu:~/.ssh/authorized_keys   
``` 
### 13). __Monitor the status of the Login node__  

Click [here](http://nic-cluster.mst.edu/ganglia/?r=hour&cs=&ce=&m=load_one&s=descending&c=MST+Production+Rocks+Cluster&h=&sh=1&z=medium&hc=4) and choose the name of the Login node (in the list __Choose a Node__).  

### 14). __Mount the $WORK directory on nic-cluster (/share/duan) to your local workstation__  

The $WORK directory ( __/share/duan__ ) contains 36T disk space. It can be mounted on your local filesystem to facilitate file trasfers. To do this, run the script 
```sh 
$ mountduan
``` 
This will create a folder named __duannas__ in your home directory and mount the file system there. The first time to run this it will ask you to verify the host, you need to answer __yes__.
Then you need to enter you SSO password. This will successfully mount the file system under your home directory.
 
To get to the mounted file system 
```sh 
$ cd ~/duannas 
``` 
Note, you will have to remount this file system every time you log out  

### 15). __Instruction for using HDF5__  

__a. Parallel version__  
```sh 
$ module load phdf5/mpich2-i12  
``` 
__b. Serial version__  
```sh
$ module load phdf5/i12  
``` 
__c. make file example for the parallel version__  

```sh 
FC=mpif90  
FFLAG=-O3 -axAVX -xSSE4.1 -r8 -zero -align -traceback -heap-arrays -fpe0 -ftrapuv  

INCLUDE=-I/share/duan/czb58/Package/HDF5/include  
LIB=-L/share/duan/czb58/Package/HDF5/lib  
LIBLINK= /share/duan/czb58/Package/HDF5/lib/libhdf5_fortran.a -lhdf5   -L/share/apps/phdf5-mpich2-i12/lib -lz  -lm -lstdc++   

srcs=  
objs=$(srcs:.f90=.o)   
h5_grid_PRW=h5_grid_PRW  
grid_PRW=h5_grid_PRW_block_B  
.SUFFIXES: .f90 .o  

all:  $(srcs) $(h5_grid_PRW) $(grid_PRW)  

.f90.o:  
	$(FC) -c $(FFLAG) $(INCLUDE) $<  
$(h5_grid_PRW): $(objs) h5_grid_PRW.o  
	$(FC) -o $@ $(LINKFLAG) h5_grid_PRW.o $(objs) $(LIB) $(LIBLINK)  
$(grid_PRW): $(objs) h5_grid_PRW_block_B.o  
	$(FC) -o $@ $(LINKFLAG) h5_grid_PRW_block_B.o $(objs) $(LIB) $(LIBLINK)  
clean:  
	/bin/rm -f $(h5_grid_PRW) *.o *.mod *.pc *.il *.d  

```  

### 16). __Change File property__  
```sh
$ chgrp -R nic-cluster-duan testPHDF5   
$ chmod -R g+rX testPHDF5   
``` 
### 17). __How to Use HDFView on NIC__   

> Please make sure that you log into __nic.mst.edu__ (not __nic-cluster.mst.edu__). __nic-cluster.mst.edu__ is for job submission only. You should never directly log into __nic-cluster.mst.edu__ .   
 
 a) If you load either of your HDF5 modules it should add it to your path.   
```sh 
$ module load phdf5/mpich-i12   
$ hdfview.sh  
``` 
 b) If you want to run it without loading any modules you can run  
```sh 
$ /share/apps/HDFView/2.11.0/bin/hdfview.sh  
```   
  
### 18). __Lustre File System__  
```sh 
$ /scratch/your_user_name  
``` 
### 19). __HDF5 problem__  

Add the following in the file ~/.bashrc  

```sh 
$ export LD_LIBRARY_PATH=/share/apps/hdf5-mpich2-i12/lib    
``` 

__assume buffered_io__  
__assume byterecl__  


### 20). __error solution__

Please verify that both the operating system and the processor support Intel(R) X87, CMOV, MMX, FXSAVE, SSE, SSE2, SSE3, SSSE3 and SSE4_1 instructions.

del "-axAVX -xSSE4.1" in makefile.

### 21). __HPCToolKit__  

The instruction for building and installing HPCToolkit: http://hpctoolkit.org/software-instructions.html  

(on nic-cluster, it is build with the option "--without-symtabAPI")  

After installing HPCToolKit, add the following command in .bashrc file.  
__export PATH=/share/duan/czb58/Package/HPCToolKit-ifort/bin:$PATH__  


Run the code as following:  
__hpcrun -e REALTIME@5000 mpirun -np 48 curvdns__  

Analyze the Binary and Correlate with Performance Data  

__hpcstruct --loop-fwd-subst=no curvdns__  

Once the profile data has been gathered by running the program and the information from the executable has been gathered using the hpcstruct the two sets of data need to be correlated by running the hpcprof command.

__hpcprof -S curvdns.hpcstruct -I path-to-source-code/ hpctoolkit-curvdns-measurements__  


### 22). __cmake__  

Example for setting new version of cmake   
export CMAKE_ROOT=/home/czb58/dir/for/cmake    
export PATH=/home/czb58/dir/for/cmake/bin:$PATH
   
  

### 23). __LD_LIBRARY_PATH__  

add a path to the LD_LIBRARY_PATH
```sh  
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib
```


