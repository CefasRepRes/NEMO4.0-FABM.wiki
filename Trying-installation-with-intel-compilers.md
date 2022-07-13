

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
./makenemo -n $CFG -r $REF -m $ARCH -j 4

You are installing a new configuration newconfig from AMM7_FABM with sub-components:  OCE TOP
Creating newconfig/WORK = OCE TOP for newconfig
MY_SRC directory is : newconfig/MY_SRC
cat: /gpfs/home/uck09rvu/git/NEMO4.0-FABM/mk/cpp.history: No such file or directory
Build command started on Wed Jul 13 16:03:20 2022.
->Parse configuration: start
Config file (bld): /gpfs/home/uck09rvu/git/NEMO4.0-FABM/mk/bldxag.cfg
Config file (bld): /gpfs/home/uck09rvu/git/NEMO4.0-FABM/mk/arch_nemo.fcm
WARNING: /gpfs/home/uck09rvu/git/NEMO4.0-FABM/mk/arch_nemo.fcm: LINE 51:
         %OASIS_HOME: cyclic dependency, variable not expanded
Config file (bld): /gpfs/home/uck09rvu/git/NEMO4.0-FABM/mk/cpp.fcm
->Parse configuration: 1 second
->Setup destination: start
Destination: uck09rvu@c0003.hpc.private:/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD
Make directory: /gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/cfg
->Setup destination: 0 second
->Setup build: start
->Setup build: 0 second
->Pre-process: start
No. of files scanned for PP dependency: 378
par_fabm.F90:4:0: fatal error: fabm_version.h: No such file or directory
 #  include "fabm_version.h"
 ^
compilation terminated.
cpp -P -E -traditional-cpp -Dkey_mpp_mpi -Dkey_nosignedzero -Dkey_iomput -Dkey_top -Dkey_fabm -I/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs/newconfig/BLD/inc par_fabm.F90 failed (1) at /gpfs/home/uck09rvu/git/NEMO4.0-FABM/ext/FCM/bin/../lib/Fcm/BuildSrc.pm line 741.
/gpfs/home/uck09rvu/git/NEMO4.0-FABM/cfgs

```