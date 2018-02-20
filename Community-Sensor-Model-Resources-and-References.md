# Resources

This can be a page for any definitions, acronyms, etc.

## Online Resources

[CSM 3.0.1 TRD API](http://gwg.nga.mil/documents/csmwg/documents/CSM_TRD_Appendix_C_API_Version_3.0__15_November_2010.pdf) - Technical Requirements Document for CSM3.0.1 API.

[CSM 3.0.2 Documents](https://nsgreg.nga.mil/doc/view?i=1820) - then click "URL to Access or Acquire" and download the ZIP.

[CSM presentation from the CSM working-group](http://asprspotomac.org/2013MeetingDinnerTheissKeynote.pdf)

[NAIF MDIS ik](https://naif.jpl.nasa.gov/pub/naif/pds/data/mess-e_v_h-spice-6-v1.0/messsp_1000/data/ik/msgr_mdis_v160.ti) - NAIF instrument kernel for MDIS.

[Paper about MDIS](http://www.lpi.usra.edu/meetings/mercury01/pdf/8041.pdf)


## Texts

_Introduction to Modern Photogrammetry_ by Edward M. Mikhail, James S. Bethel, J. Chris McGlone - Useful for photogrammetry fundamentals. We pulled collinearity equations from here.

Utility of Viking Orbiter Images and Products for Mars Mapping
http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.308.1626&rep=rep1&type=pdf

## Local (Developer) Resources

CSM 3.0.1 API Doxygen - file:///work/projects/isis/latest/Pinhole/html/index.html


# Definitions

# Acronyms

**CSM**: community sensor model

**ISD**: image support data

**SET**: sensor exploitation tool

**TRD**: technical requirements document


# CSM Tips

broad overview example for MDIS CSM: https://github.com/USGS-Astrogeology/CSM-SET/blob/master/notebooks/Creating%20a%20Camera%20Model%20Object.ipynb

Astro has several Github sites too for the various parts.
[this site](https://github.com/USGS-Astrogeology/CSM-CameraModel)
[CSM wrapped in Python](https://github.com/USGS-Astrogeology/CSM-CyCSM)
[SPICE for CSM](https://github.com/USGS-Astrogeology/CSM-SpiceISD)

## csm::Error::UNSUPPORTED_FUNCTION

csm::Error has an UNSUPPORTED_FUCTION type, could be useful in sensor model classes where a pure virtual doesn't make sense to be re-implemented for the particular derived sensor model.

Example:

```c++
throw csm::Error(csm::Error::UNSUPPORTED_FUCTION,
                 "Unsupported function",
                 MdisNacSensorModel::getIlluminationDirection");
```