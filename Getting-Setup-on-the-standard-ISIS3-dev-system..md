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

4. update setup.py for CSM-CameraModel for your locally built libcsm. My example: 
https://github.com/USGS-Astrogeology/CSM-CameraModel/compare/master...kberryUSGS:isis3-dev
Then, run  `python setup.py develop` again in CSM-CameraModel
Then, hopefully `python -c "import usgscam"`
produces no output for you like it did for me.

5. `conda install pytest`

At this point, I can open `python` and `import usgscam` without problems and run `pytest tests`. The above solution was very much a 'force it to work' solution and not intended to be the correct way to install this.

6. `conda install jupyter matplotlib pandas spiceypy gdal pyproj pvl`

Now, running `jupyter notebook` will allow you to play with the notebooks in `CSM-SET`