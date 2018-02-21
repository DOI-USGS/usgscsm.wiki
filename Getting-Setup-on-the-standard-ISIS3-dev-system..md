0. Switch to using bash 
1. Setting up the anaconda environment, forking, and cloning all forks: 
```
conda create -n CSM 
source activate CSM
conda config --add channels conda-forge
conda install -c conda-forge numpy cython
git clone <your fork of CSM-CyCSM>
git clone <your fork of csm>
git clone <your fork of CSM-CameraModel>
```
2. build a local libcsm 

 cd into your clone of `csm` and run:

```
make -f Makefile.linux64 all install clean INSTDIR=/scratch/csm
```
(or the `INSTDIR` of your choice) 

3. build cycsm using the locally build libcsm
cd into your checkout of CSM-CyCSM
update the `setup.py` to include the appropriate paths for your locally built libcsm. My example: 
https://github.com/kberryUSGS/CSM-CyCSM/commit/259bc400656e4df3afebd28a03d75ce46ebe8e91

Then run `python setup.py install`

4. update setup.py for CSM-CameraModel for your locally built libcsm. My example: https://github.com/kberryUSGS/CSM-CameraModel/commit/936b287c3c6186f0df1af679860614fd4c713726
Then, run  `python setup.py develop` again in CSM-CameraModel
Then, hopefully `python -c "import usgscam"`
produces no output for you like it did for me.

At this point, I can open `python` and `import usgscam` without problems, but I can't run pytest. Also, Tyler tested this and had the same errors as before so... please edit / update this doc as needed.

Grab bag of possible solutions:
`export LD_LIBRARY_PATH = /scratch/csm/lib/` (or the libcsm install dir)? 
