__This guide will help you run the code on Theta__  

__1. Project Name__  

You can find active project names that your account is associated with by running the command:  
```sh  
myprojectquotas   
```

__2. Logging in__  

```sh  
$ ssh userID@theta.alcf.anl.gov  
```  

__3. XC40 Machine Overview__  


| Theta           | Description   | Aggregate     |
|-----------------|---------------|---------------|
| Compute Nodes   | Intel KNL 7230| 4,392         |
| Compute Cores   |  64           | 281,088       |
| Compute Memory  | 192 GB        | 843,264 GB    |
| Compute SSD     | 128 GB        | 562,176 GB    |
| Project File system| Lustre     |   10 PB       |
 
__4. Submit the Job__  

To run jobscript.sh with 10 nodes for a maximum of 15 minutes and charge the job to the project duanl:

```sh  
$ qsub -n 10 -t 15 -A MyProject jobscript.sh
```  

__5. Script Method__   

```sh 
-n NN       - number of nodes (-n 64 for 64 nodes)  
-t time     - running time (-t 5 for 5 minutes, -t 01:10:20 for 1 hr 10 min 20 sec) 
-A Project  - project (-A YourProject) 
``` 

__6. Sample Script__  

```sh 
#!/bin/bash
#COBALT -t 30
#COBALT -n 1
#COBALT -A duanl 

aprun -n 64 -N 64 curvdns 
``` 

Here -n is the total number of MPI ranks in the job and -N is the number of ranks per node.

```sh 
#!/bin/bash
#COBALT -t 0:30:00
#COBALT -n 500
#COBALT -A duanl 
##COBALT -q debug-flat-quad 

aprun -n 32000  ./curvdns
```
Using __500__ nodes, __500x64 = 32000__ cores.

__7. Submitting a Script Job__ 

Cobalt requires that the script file has the execute bit set: 
```sh
chmod +x myscript.sh 
```
To submit this script, you might use the following (on the login node): 
```sh 
qsub  myscript.sh 
```

__8. Interactive Jobs__  

```sh 
qsub -A <project_name> -t <mins> -n <nodes> -I  
``` 
```sh 
qsub -A duanl -t 30 -q debug-flat-quad  -n 1 -I  
``` 

__9. Allocation Details__  

```sh 
sbank 
``` 


__10. Working Directory__  

```sh 
/projects/duanl/
``` 

__11. Compiling Errors__  

Please put the following line in the file: __.bashrc__ 
```sh  
export NO_DYNAMIC=1
``` 
__12. Loaded Modulefile__   

```sh 
module load cray-hdf5-parallel/1.8.16
```



