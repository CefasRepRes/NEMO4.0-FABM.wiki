To test NEMO installation, a number of test cases are provided. 

## AMM12

This standard test case can be used to verify aspects of the shelf configuration. Use will also confirm that XIOS has been compiled correctly. 

Further information about this test case, as well as others, can be found [here](https://sites.nemo-ocean.io/user-guide/cfgs.html). 

Files required to run the test case can be sourced from [here](https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/) using:
```
~/NEMO/NEMO4.0-FABM/cfgs/AMM12]$ wget "https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/r4.2.0/AMM12_v4.2.0.tar.gz"
```

To run the test case: 

1. Update the following variables within `add_mod_ada_intel.sh`, then compile using `sbatch make_nemo.sbatch`
```
CFG="AMM12-test"
REF="AMM12"
```

This will create a new experiment, `AMM12-test`, based on the original `AMM12` configuration. 

2. Link all the required [input files](https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/) into the new experiment directory, `AMM12-test/EXP00`. 

3. Within the run directory (EXP00), submit: `sbatch run_nemo.sbatch`, where this file includes, e.g.: 
```
#!/bin/bash
#SBATCH -p cefas-ib-28-128
#SBATCH --qos=cefas-ib
#SBATCH -o %j-nemo.out
#SBATCH -e %j-nemo.err
#SBATCH -t 00:20:00
#SBATCH --job-name=nemo
#SBATCH --ntasks=4
#SBATCH -x i0030

module purge
source ~/NEMO/NEMO4.0-FABM/add_mod_ada_intel.sh

mpirun ./nemo
```

NB. Regular output from NEMO will appear in `ocean.output` files rather than the specified stdout locations. 

Results files format can be defined within `file_def_nemo-oce.xml`. 

