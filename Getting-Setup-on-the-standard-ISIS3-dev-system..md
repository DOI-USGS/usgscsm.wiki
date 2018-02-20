(0) Switch to using bash 
(1) Setting up the anaconda environment, forking, and cloning all forks: 
```
conda create -n CSM 
source activate CSM
conda config --add channels conda-forge
conda install -c conda-forge numpy cython
git clone <your fork of CSM-CyCSM>
git clone <your fork of csm>
git clone <your fork of CSM-CameraModel>
```
(2) build a local libcsm 
 cd into your clone of `csm` and run:

```
make -f Makefile.linux64 all install clean INSTDIR=/scratch/csm
```
(or the `INSTDIR` of your choice) 

(3) build cycsm using the locally build libcsm
cd into your checkout of CSM-CyCSM
update the `setup.py` to include the appropriate paths for your locally built libcsm. My example: https://github.com/kberryUSGS/CSM-CyCSM/commit/db9b932daff3b3cf9eabb3fd74ba73e7573fd63f

Then run `python setup.py install`