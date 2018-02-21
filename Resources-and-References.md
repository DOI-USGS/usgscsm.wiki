# Resources

This can be a page for any definitions, acronyms, etc.

Astro has several Github sites too for the various parts.
* [this site](https://github.com/USGS-Astrogeology/CSM-CameraModel)
* [CSM wrapped in Python](https://github.com/USGS-Astrogeology/CSM-CyCSM)
* [Restful-Spice for CSM](https://github.com/USGS-Astrogeology/Restful-Spice)
* [old SPICE for CSM](https://github.com/USGS-Astrogeology/CSM-SpiceISD)
* [old camera-mode repo wiki](https://github.com/USGS-Astrogeology/camera_model/wiki)
## Online Resources

Short Astro [abstract](https://www.dropbox.com/s/4il9tf39ua6h8vm/Hare_CSM_SPICE_sandbox_PSIDA_2018_v3.doc?dl=0) from PSIDA

Short Astro [presentation 2017](https://www.dropbox.com/s/15rzy9re6w4qmza/Hare_GXP_CameraSensorModels.pptx?dl=0) , [internal](https://docs.google.com/presentation/d/1vM2PwIenaaRWkbxiUoQi1lCowvgytqkqt7NhO094fHo/edit?ts=5a8c3c07#slide=id.p)

[CSM 3.0.1 TRD API](http://gwg.nga.mil/documents/csmwg/documents/CSM_TRD_Appendix_C_API_Version_3.0__15_November_2010.pdf) - Technical Requirements Document for CSM3.0.1 API.

[CSM 3.0.2 Documents](https://nsgreg.nga.mil/doc/view?i=1820) - then click "URL to Access or Acquire" and download the ZIP.

[CSM presentation](http://asprspotomac.org/2013MeetingDinnerTheissKeynote.pdf) from the CSM working-group

NGA [Frame Sensor Model Metadata Profile](http://www.gwg.nga.mil/documents/csmwg/documents/Frame_Formulation_Paper_Version_2.1_July2011.pdf)

[NAIF MDIS ik](https://naif.jpl.nasa.gov/pub/naif/pds/data/mess-e_v_h-spice-6-v1.0/messsp_1000/data/ik/msgr_mdis_v160.ti) - NAIF instrument kernel for MDIS.

[Paper about MDIS](http://www.lpi.usra.edu/meetings/mercury01/pdf/8041.pdf)


## Texts

_Introduction to Modern Photogrammetry_ by Edward M. Mikhail, James S. Bethel, J. Chris McGlone - Useful for photogrammetry fundamentals. We pulled collinearity equations from here.

Utility of Viking Orbiter Images and Products for Mars Mapping
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.308.1626&rep=rep1&type=pdf

## Related

[BAE RSM](http://www.asprs.org/a/publications/proceedings/portland08/0017.pdf) Replacement Sensor Model (RSM) is a generic sensor model...

## Local (Developer) Resources

CSM 3.0.1 API Doxygen - file:///work/projects/isis/latest/Pinhole/html/index.html

# Definitions

# Acronyms

**CSM**: community sensor model

**ISD**: image support data

**SET**: sensor exploitation tool

**TRD**: technical requirements document


# CSM Working Example

If you want to checkout an MDIS-NAC framing camera you can (tested on OSX, Ubuntu, and Fedora):
* conda install -c usgs-astrogeology usgscam  # Create a conda env
* source activate usgscamera  # Activate the env
* git clone https://github.com/USGS-Astrogeology/CSM-SET  # Pull our example sensor exploitation tool
* cd CSM-SET
* jupyter notebook
* Inside of the notebooks director, is canned data file and associated notebook: "Creating a Camera Model Object"  This should just work.
Here is the rendered overview example for [MDIS CSM](https://github.com/USGS-Astrogeology/CSM-SET/blob/master/notebooks/Creating%20a%20Camera%20Model%20Object.ipynb)

## csm::Error::UNSUPPORTED_FUNCTION

csm::Error has an UNSUPPORTED_FUCTION type, could be useful in sensor model classes where a pure virtual doesn't make sense to be re-implemented for the particular derived sensor model.

Example:

```c++
throw csm::Error(csm::Error::UNSUPPORTED_FUCTION,
                 "Unsupported function",
                 MdisNacSensorModel::getIlluminationDirection");
```