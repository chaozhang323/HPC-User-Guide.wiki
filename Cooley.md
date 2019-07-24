Cooley has a total of 126 compute nodes; each node has 12 CPU cores and one NVIDIA Tesla K80 dual-GPU card. 384GB RAM per node.

```sh 
qsub -n 5 -t 10 -A MyProject ./test.sh
```

Interactive mode
```sh 
qsub -I -n 1 -t 30
```

__Example: Running OpenFOAM using Singularity__ 