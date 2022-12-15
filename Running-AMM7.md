## AMM7

The AMM7 configuration is used for both NEMO and NEMO-ERSEM applications. 

A core test case is provided by PML in this repository (NEMO v4.0.4). 

NB. JMMP also provide a test case [here](https://github.com/JMMP-Group/CO_AMM7). However, at the time of testing, this was based on NEMO v4.0.2. 

### Compiling AMM7 NEMO

NB. NEMO makes use of both FABM (for coupling) and XIOS (for input/output). Both these have been compiled centrally on HPC, so there is no need for each user to recompile locally. 

1. Clone this repository into your homespace. 

2. Edit this file as follows: 
   1. point towards your own NEMO installation. 
   1. set AMM7 as your reference directory. 
   1. set a name for your AMM7 run directory. 

3. Compile using the following script: make_nemo.sbatch

### Running AMM7 NEMO

To run NEMO, you need a number of different input files. 

For the AMM7 reference case here, files have been obtained from PML, and are available here: /gpfs/data/cefas-shared/ 



