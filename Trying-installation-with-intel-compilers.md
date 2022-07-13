

## Install xios


## Install FABM
Following
https://github.com/fabm-model/fabm/wiki/Building-and-installing

```
cmake /gpfs/home/uck09rvu/git/fabm -DFABM_HOST=nemo
make
```

In this case I compiled in the code directory.  

## Install NEMO-FABM
Following
https://github.com/pmlmodelling/NEMO4.0-FABM/wiki/Example-Compilation

In add_mod_ada_intel.sh
```
export FABM_HOME=/gpfs/home/uck09rvu/git/fabm
export XIOS_HOME=/gpfs/home/uck09rvu/git/xios-2.5
NEMO_HOME=/gpfs/home/uck09rvu/git/NEMO4.0-FABM

ARCH="UEAADA_INTEL"
CFG="newconfig"
REF="AMM7_FABM"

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
mpifort -o trdtrc.o -I/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/inc -J/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/inc -r8 -i4 -init=zero -init=arrays -traceback -debug  minimal -debug inline-debug-info -O2 -fp-model consistent -I/gpfs/software/ada/netcdf/4.7.4/openmpi/intel-2020-4-cefas/include -I/gpfs/software/ada/hdf5/1.10.6/openmpi/intel-2020-4-cefas/include -I/gpfs/home/uck09rvu/git/xios-2.5/inc -c /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/ppsrc/nemo/trdtrc.f90
/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/ppsrc/nemo/par_fabm.f90(14): error #7002: Error in opening the compiled module file.  Check INCLUDE paths.   [FABM]
   USE fabm
-------^
/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/ppsrc/nemo/par_fabm.f90(24): error #6457: This derived type name has not been declared.   [TYPE_FABM_MODEL]
   CLASS (type_fabm_model), POINTER :: model !FABM model instance
----------^
ifort: command line warning #10006: ignoring unknown option '-J/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/inc'
compilation aborted for /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/ppsrc/nemo/par_fabm.f90 (code 1)
fcm_internal compile failed (256)
gmake: *** [par_fabm.o] Error 1
gmake: *** Waiting for unfinished jobs....
ifort: command line warning #10006: ignoring unknown option '-J/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/inc'
ifort: command line warning #10006: ignoring unknown option '-J/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/inc'
gmake -f /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/Makefile -j 4 all failed (2) at /gpfs/home/uck09rvu/git/NEMO4.0-FABM/ext/FCM/bin/../lib/Fcm/Build.pm line 597.
->Make: 1 second
->TOTAL: 6 seconds
Build failed on Wed Jul 13 17:08:09 2022.
/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs
[@c0003 NEMO4.0-FABM]$

```