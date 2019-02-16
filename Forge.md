### 1). __Logging in to $HOME__

Using a terminal program (eg, Putty, secure shell, ssh for a terminal) connect to the host  
```sh  
$ ssh joeminer@forge.mst.edu 
``` 
using your Missouri S&T SSO ID and password.

### 2). __Loaded Modules__  

module load fftw/openmpi_ib/intel2015.2.164/3.3.4  
module load intel/2015.2.164  
module load openmpi/intel/15/ib  
module load hdf/5/openmpi_ib/intel/1.8.14  
module load cmake/3.2.1  

### 3). __Forge wiki__   
For more information, please see the link:  
```sh  
wiki.mst.edu/itrst/pub/forge  
```

### 4). __Compile DNSMST__  

```sh  
FC=mpif90 cmake -D CMAKE_BUILD_TYPE=RELEASE -D_enable_lustre=OFF <CMakeLists_path>  
FC=mpif90 cmake -D CMAKE_BUILD_TYPE=DEBUG -D_enable_lustre=OFF <CMakeLists_path>  
```

### 5). __Interactive Job__  

The following command line shows how to reserve 2 nodes, each has 48 CPUs, for 30 minutes. '-p' is the option for a specific node. 'free' and 'requeue' are for some public nodes.

After you get the nodes, please run the code by typing 'mpirun ./curvdns'.



```sh  
salloc -N 2 --tasks-per-node=48 -p duan --time=00:30:00  
```

```sh  
salloc -N 2 --tasks-per-node=48 -p free --time=00:30:00  
```

```sh  
salloc -N 2 --tasks-per-node=48 -p requeue --time=00:30:00  
``` 

Or, you can reserve the CPUs by typing the following command. It will reserve 96 CPUs for 30 minutes. After you get the nodes, please run the code by typing 'mpirun ./curvdns'.

```sh  
salloc --ntasks=96 -p duan --time=00:30:00 
```

### WARNING: for the above examples, we cannot using the command, 'mpirun -np 96 ./curvdns' , to run the code. 




