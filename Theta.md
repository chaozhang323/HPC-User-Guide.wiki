__This guide will help you run the code on Theta__  

__1. Logging in__  

```sh  
$ ssh userID@theta.alcf.anl.gov  
```  

__2. Project Name__  

You can find active project names that your account is associated with by running the command:  
```sh  
$ myprojectquotas   
```

__3. Allocation Details__  
You can check the allocation details by typing the command: 

```sh 
$ sbank 
``` 

__4. Working Directory__  
Please run the code in the following working directory: 

```sh 
/projects/ultrafastxrayADSP/
``` 

__5. XC40 Machine Overview__  


| Theta           | Description   | Aggregate     |
|-----------------|---------------|---------------|
| Compute Nodes   | Intel KNL 7230| 4,392         |
| Compute Cores   |  64           | 281,088       |
| Compute Memory  | 192 GB        | 843,264 GB    |
| Compute SSD     | 128 GB        | 562,176 GB    |
| Project File system| Lustre     |   10 PB       |
 
__6. Submit the Job__  

To run jobscript.sh with 10 nodes for a maximum of 15 minutes and charge the job to the project duanl:

```sh  
$ qsub -n 10 -t 15 -A ultrafastxrayADSP jobscript.sh
```  
Or you can put all the information (time, project name etc) in the job script file: jobscript.sh.

__7. Script Method__   

```sh 
-n NN       - number of nodes (-n 64 for 64 nodes)  
-t time     - running time (-t 5 for 5 minutes, -t 01:10:20 for 1 hr 10 min 20 sec) 
-A Project  - project (-A YourProject) 
``` 

__8. Sample Script__  

```sh 
#!/bin/bash
#COBALT -t 30
#COBALT -n 1
#COBALT -A ultrafastxrayADSP 

aprun -n 64 -N 64 curvdns 
mpiexec -np 64  python /path-to-file/sample.py
``` 

Here -n is the total number of MPI ranks in the job and -N is the number of ranks per node.

```sh 
#!/bin/bash
#COBALT -t 0:30:00
#COBALT -n 500
#COBALT -A ultrafastxrayADSP 
##COBALT -q debug-flat-quad 

aprun -n 32000  ./curvdns
mpiexec -np 32000  python /path-to-file/sample.py
```
Using __500__ nodes, __500x64 = 32000__ cores.

__9. Submitting a Script Job__ 

Cobalt requires that the script file has the execute bit set: 
```sh
chmod +x myscript.sh 
```
To submit this script, you might use the following (on the login node): 
```sh 
qsub  myscript.sh 
```

__10. Interactive Jobs__  

```sh 
qsub -A <project_name> -t <mins> -n <nodes> -I  
``` 
```sh 
qsub -A ultrafastxrayADSP -t 30 -q debug-flat-quad  -n 1 -I  
``` 

__11. Check the current loaded modules__   

```sh 
module list
```

__12. Check the available modules__   

```sh 
module avail
```

__13. Check the detail information of modules__ 

You can type the following command to check the detail information for one specific module.  
```sh  
module show cray-hdf5-parallel/1.8.16
``` 
In the above, "cray-hdf5-parallel/1.8.16" is a specific module.

__14. Account Information__  

https://accounts.alcf.anl.gov/

__15. Transfer Data__  

Please read the following link to setup the Globus account. The Endpoint for Theta is: __alcf#dtn_theta__
```sh
https://www.alcf.anl.gov/user-guides/using-globus
``` 

__16. Job Status__  

Please use the following link to check the job status. 
```sh   
https://status.alcf.anl.gov/theta/activity
``` 

__17. Debug Queue__  

There are two Debug Queues:
```sh 
debug-flat-quad 
debug-cache-quad 
```  
Debug queue jobs may not request more than 8 nodes. The request time should be less than or equal to 1 hour. Please remember that each compute node has 64 cores. But you can use less than 64 cores on each node. 

__18. Production Queue__ 

The job should be greater than or equal to 128 nodes for the production queue. If the request nodes = 128 nodes, the request time should be less than or equal to 3 hours.  

__17. OpenFOAM Example__ 

The following folder shows the scripts files for submitting OpenFOAM Jobs. 
```sh 
/gpfs/mira-home/projects/OpenFOAM/cfdguy-5.x/run/tutorials/incompressible/pimpleFoam/LES/cfdguy_channel395/scriptsForTheTaking/Theta
``` 
