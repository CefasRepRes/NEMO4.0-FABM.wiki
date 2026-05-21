NB. All components should be compiled on the nodes where the model is intended to run. 

| Components  |
|---|
| https://github.com/CefasRepRes/xios-2.5     |
| https://github.com/fabm-model/fabm          |
| https://github.com/CefasRepRes/NEMO4.0-FABM |

## Install xios 2.5
Following instructions here: https://github.com/CefasRepRes/xios-2.5

In brief, the following command is submitted to the relevant nodes, using `run_make.sbatch`:
```
./make_xios --job 8 --arch UEAADA_INTEL
```

## Install FABM
FABM can be sourced from the following repository: https://github.com/fabm-model/fabm/

From instructions provided [here](https://github.com/fabm-model/fabm/wiki/Building-and-installing), the key steps to follow are:

1. Create a build directory, e.g., `$HOME/local/fabm`

2. Run the compilation within the build directory, on the required nodes where NEMO will run. 

This can be achieved with the script [make_fabm.sbatch](https://github.com/CefasRepRes/NEMO4.0-FABM/make_fabm.sbatch), which contains:  
```
source <path-to-NEMO>/add_mod_ada_intel.sh
cmake <path-to-FABM-source> -DFABM_HOST=nemo
make
make install
```
This example installs in `$HOME/local/fabm/nemo/`, with `add_mod_ada_intel.sh` defining the modules and path to the NEMO source. 

NB. The default FABM installation path is `$HOME/local/fabm`. To install in a different path, e.g., `FABM_HOME` (specified in `add_mod_ada_intel.sh`), then update the cmake command as follows: 
```
cmake <path-to-FABM-source> -DCMAKE_INSTALL_PREFIX=<path-to-FABM-build> -DFABM_HOST=nemo
```

## Install NEMO-FABM
Following https://github.com/pmlmodelling/NEMO4.0-FABM/wiki/Example-Compilation, 

But with the following changes:
* create `arch/UEA/arch-UEAADA_INTEL.fcm` based on one of PML's arch for FABM (the other fcm files are not prepared for FABM).
* modify `add_mod_ada_intel.sh` with modules and environment variables
* modify `FC_MODSEARCH` in `ext/FCM/lib/Fcm/Config.pm` to avoid the use of `-J` for modules, which is specific to gfortran.

To compile on UEA HPC, use: 
```
sbatch make_nemo.sbatch
```

The required modules and paths to FABM, XIOS and NEMO are sourced from [`add_mod_ada_intel.sh`](https://github.com/CefasRepRes/NEMO4.0-FABM/add_mod_ada_intel.sh), and should be updated to match the relevant local installation paths. 

Within here, three variables are also used: `ARCH`, `CFG` and `REF`. 

ARCH defines the relevant HPC configurations in use, e.g. UEAADA_INTEL, however, CFG and REF define the NEMO configuration and will require updating for the run of interest (e.g., AMM12, AMM7 or AMM15). 

### Testing compilation

Initialise compile directory with a dry-run compile. This step allows you to check that you are creating what you expect, and to make changes to the cpp file and MY_SRC directory if different from the reference configuration
```
printf 'y\nn\nn\ny\nn\nn\nn\nn\n' |./makenemo -n $CFG -r $REF -m $ARCH -j 0
```

Perform a clean compile to remove any old build files:
```
./makenemo -n $CFG -r $REF -m $ARCH -j 4 clean
```

Full compilation:
```
[@c0003 NEMO4.0-FABM]$ ./makenemo -n $CFG -r $REF -m $ARCH -j 4
(...)
mpifort -o nemo.o -I/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig2/BLD/inc -r8 -i4 -init=zero -init=arrays -traceback -debug  minimal -debug inline-debug-info -O2 -fp-model consistent -I/gpfs/software/ada/netcdf/4.7.4/openmpi/intel-2020-4-cefas/include -I/gpfs/software/ada/hdf5/1.10.6/openmpi/intel-2020-4-cefas/include -I/gpfs/home/uck09rvu/git/xios-2.5/inc -I/gpfs/home/uck09rvu/local/fabm/nemo//include -c /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig2/WORK/nemo.f90
fcm_internal load:F nemo nemo.o nemo.exe
ar: creating /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig2/BLD/tmp/lib__fcm__nemo.a
mpifort -o nemo.exe /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig2/BLD/obj/nemo.o -L/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig2/BLD/lib -l__fcm__nemo -hbyteswapio -L/gpfs/software/ada/hdf5/1.10.6/openmpi/intel-2020-4-cefas/lib -L/gpfs/software/ada/netcdf/4.7.4/openmpi/intel-2020-4-cefas/lib -lnetcdff -lnetcdf -lhdf5_hl -lhdf5 -lz -L/gpfs/home/uck09rvu/git/xios-2.5/lib -lxios -lstdc++ -L/gpfs/home/uck09rvu/local/fabm/nemo//lib -lfabm
->Make: 151 seconds
->TOTAL: 163 seconds
Build command finished on Fri Jul 15 10:31:46 2022.
```

NB. Once confident the above works, make sure to compile on the correct nodes using `make_nemo.sbatch`.