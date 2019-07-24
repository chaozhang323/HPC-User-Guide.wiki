Cooley has a total of 126 compute nodes; each node has 12 CPU cores and one NVIDIA Tesla K80 dual-GPU card. 384GB RAM per node.

```sh 
$ qsub -n 5 -t 10 -A MyProject ./test.sh
```

Interactive mode
```sh 
$ qsub -I -n 1 -t 30
```

__Example: Running OpenFOAM using Singularity__  

download the singularity image for OpenFOAM from DockerHub.
```sh  
$ singularity pull docker://openfoam/openfoam6-paraview54
```

```sh 
$ LD_PRELOAD="" singularity shell -B  /lus/theta-fs0/projects/ultrafastxrayADSP  /home/czhang/singularity-images/openfoam6-paraview54_latest.sif
$ source /opt/openfoam6/etc/bashrc
```  




