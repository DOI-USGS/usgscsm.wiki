These stereo-pair image sets and metadata are for testing camera models within the Astrogeology (USGS) Community Sensor Model (CSM) software. Software applications with support for our CSM includes [BAE's Socet GXP](https://www.geospatialexploitationproducts.com/content/socet-gxp/), [NASA Ames Stereo Pipeline](https://ti.arc.nasa.gov/tech/asr/groups/intelligent-robotics/ngt/stereo/), and initial support in [Astro's ISIS3](https://github.com/DOI-USGS/ISIS3). While not tested, the use of the Astrogeology CSM camera models and these stereo models may work in applications like Harris Corp's Envi, Esri's ArcGIS Pro, Hexagon's ERDAS Imagine, OSGeo's OSSIM.

**USGS CSM library** (usgscsm): https://github.com/DOI-USGS/usgscsm

**Abstraction Layer for Ephemerides** (ALE): https://github.com/DOI-USGS/ale

**Reference**: Laura, J. R., Mapel, J., & Hare, T., 2020, Planetary Sensor Models Interoperability Using the Community Sensor Model Specification, Earth and Space Science, Vol. 7, Issue 6, DOI: https://doi.org/10.1029/2019EA000713 

**Knoten** is an independent CSM Python-based testing environment and also maintains a list of current supported instruments in the USGS CSM library: https://github.com/USGS-Astrogeology/knoten

**APPL-Tools** (Astrogeology Planetary Photogrammetry Lab) is an environment with scripts to help prepare images (and other data) for Socet GXP and connect GXP and ASP's _pc_align_: https://github.com/AndrewAnnex/APPL-Tools

***
To test these models in Socet GXP see this thread (recommended 4.5.x, 4.4.0 or 4.4.2 -- **not 4.4.1**): https://github.com/DOI-USGS/usgscsm/wiki/GXP:-USGSCSM-library-installation-for-Socet-GXP
***

* *_tiff.zip contains the stereo images in TIFF format, CSM required Image Support Data (ISD) metadata as .json files, and also has USGS-finalized output products (DEM and orthophotos) as processed in BAE's Socet SET.
* *_cub.zip contains the stereo images in ISIS3 cube format and CSM required Image Support Data (ISD) metadata as .json files.

## Mars HiRISE (image credits: NASA/JPL/UArizona HiRISE Team/USGS)
* Mars2020 Jezero N test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HiRISE/Mars2020_Jezero_N_ESP_037330_1990_browse.jpg), [*_tiff.zip 1.5GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HiRISE/Mars2020_Jezero_N_IAU_tiff.zip), [*_cub.zip 1.1GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HiRISE/Mars2020_Jezero_N_IAU_cub.zip))
* Triolet test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HiRISE/Triolet_Crater_ESP_011969_1425_browse.jpg), [*_tiff.zip 3.1GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HiRISE/Triolet_Crater_tiff.zip), [*_cub.zip 1.3GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HiRISE/Triolet_Crater_cub.zip))

## Mars CTX (image credits: NASA/JPL/MSSS Context Team/USGS)
* Mars2020 NE Syrtis XC (Center) test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/CTX/B17_016219_1978_XN_17N282W_browse.jpg), [*_tiff.zip 211MB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/CTX/M2020_NE_Syrtis_XC_tiff.zip), [*_cub.zip 82MB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/CTX/M2020_NE_Syrtis_XC_cub.zip))

## Mars HRSC (image credits: ESA/DLR/HRSC Team)
* Gale Crater test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HRSC/h4235_0001_nd2_crop_browse.jpg), [*_cub.zip 51MB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/HRSC/Gale_Crater_orbit_h4235_cub.zip))

## the Moon LROC NAC (image credits: NASA/ASU LROC Team/USGS)
* Fresh Crater East of Lents test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/LROC_NAC/Fresh_Crater_M1127782730LE_browse.jpg), [*_cub.zip 2.4GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/LROC_NAC/Fresh_Crater_East_of_Lents_cub.zip))
* Manilus test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/LROC_NAC/Manilus_M1121188383RE_browse.jpg), [*_cub.zip 2GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/LROC_NAC/Manilus_cub.zip))
* Nubium *challenging* test set, ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/LROC_NAC/Nubium_browse.jpg), [*_cub.zip 2GB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/LROC_NAC/Nubium_cub.zip))

## the Moon MiniRF (NASA/APL/IRSO/USGS)
* King Crater test set ([sample Jpeg](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/MiniRF/LSZ_01636_1CD_XKU_09N120_S1.8bit_browse.jpg), [*_cub.zip 859MB](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/MiniRF/Kingcrater_cub.zip))

## the Moon Kaguya 
* coming

## Mercury MDIS
* coming

## Europa Cassini ISS
* coming

## Galileo SSI
* coming

***

All data in the these downloads are within the public domain and optional credit for the data can be assigned to NASA or ESA, the individual instrument teams, and for the output products to USGS. File downloads: [https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/)

contact:
Trent Hare
thare@usgs.gov
