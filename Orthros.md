__Create an Environment__ 
```sh 
$ conda create -n myenv python=3.6.8
``` 
To activate this environment, use
```sh 
$ conda activate myenv
``` 
To deactivate an active environment, use
```sh 
$ conda deactivate
``` 

conda install pytorch torchvision cudatoolkit=9.0 -c pytorch
pip install opencv-python
conda install -c conda-forge scikit-image
conda install scikit-learn


__Installation of Serial HDF5__  

```sh
$ export CC=icc  
$ export F9X=ifort  
$ export CXX=icpc  
```
```sh 
$ cd ~/hdf5-1.8.14  
$ ./configure --prefix=/path/to/install/hdf5 --enable-fortran --enable-cxx
$ make  
$ make check  
$ make install  
$ make check-install  
``` 
__Installation of Parallel HDF5__  
   
```sh 
$ cd hdf5-1.8.14    
$ export CC=mpicc   
$ export FC=mpif90   
$ ./configure --prefix=/path/to/install/hdf5 --enable-fortran --enable-shared
$ make (or make -j 4 )  
$ make install  
``` 
In cshell, please use  
```sh 
setenv CC mpicc  
setenv FC mpif90  
```


__Installation of Python__  

```sh 
$ ./configure --prefix=/path/to/install/Python 
$ make 
$ make test
$ make install
``` 

__Installation of Parallel h5py__  

```sh 
$ export CC=mpicc
$ python setup.py configure --mpi --hdf5=/path/to/parallel/hdf5
$ python setup.py build
$ python setup.py install
``` 


