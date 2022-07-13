

## Install xios


## Install FABM
Following
https://github.com/fabm-model/fabm/wiki/Building-and-installing

```
cmake /gpfs/home/uck09rvu/git/fabm -DFABM_HOST=nemo
```
In this case I compiled in the code directory.  

## Install NEMO-FABM
Following
https://github.com/pmlmodelling/NEMO4.0-FABM/wiki/Example-Compilation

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
```