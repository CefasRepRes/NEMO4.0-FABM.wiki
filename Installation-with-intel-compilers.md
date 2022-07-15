

## Install xios 2.5
Following instructions here: https://github.com/CefasRepRes/xios-2.5

In brief:
```
./make_xios --job 8 --arch UEAADA_INTEL
```

## Install FABM
Following
https://github.com/fabm-model/fabm/wiki/Building-and-installing

```
source ~/git/NEMO4.0-FABM/add_mod_ada_intel.sh
cmake /gpfs/home/uck09rvu/git/fabm -DFABM_HOST=nemo
make
make install
```
Installs in `$HOME/local/fabm/nemo/`


## Install NEMO-FABM
Following
https://github.com/pmlmodelling/NEMO4.0-FABM/wiki/Example-Compilation
But with the following changes:
* create arch/UEA/arch-UEAADA_INTEL.fcm based on one of PML's arch for FABM (the other fcm files are not prepared for FABM).
* modify add_mod_ada_intel.sh with modules and environment variables
* modify FC_MODSEARCH in ext/FCM/lib/Fcm/Config.pm to avoid the use of -J for modules, which is specific to gfortran.


In add_mod_ada_intel.sh
```
source /etc/profile.d/modules.sh
module purge

module load git/2.27.0
module load cmake/3.16.5
module add intel/2020-4
module add netcdf/4.7.4/parallel/intel-2020-4-openmpi-cefas
module add hdf5/1.10.6/intel-2020-4-openmpi-cefas
module add mpi/openmpi/4.0.4/intel/ib-intel-2020-4-cefas

#export FABM_HOME=/gpfs/home/uck09rvu/git/fabm
export FABM_HOME=/gpfs/home/uck09rvu/local/fabm/nemo/
export XIOS_HOME=/gpfs/home/uck09rvu/git/xios-2.5
export NEMO_HOME=/gpfs/home/uck09rvu/git/NEMO4.0-FABM

ARCH="UEAADA_INTEL"
CFG="newconfig2"
REF="AMM7_FABM"
```


Load OS modules and set environment variables
```
source ./add_mod_ada_intel.sh
```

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