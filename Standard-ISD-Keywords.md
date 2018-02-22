We will be designing our own standards for **Image Support Data (ISD)** keywords to be used by our **Community Sensor Models (CSM's)** simplify creating the proper **ISD** for each **CSM**.

# Why We Need an ISD Keyword Standard

* Any **Sensor Exploitation Tool (SET)** must be able to use any **CSM**.
* To initialize a **CSM**, you must have a **model state string** or **ISD** object.
* The **CSM Plugin** will expect certain parameter (keyword) names in order to create a valid sensor model.
* The **CSM Plugin** must know what values each parameter (keyword) contains.
* Anyone can use our **CSM's** with their own **SET's** if they provide or create an appropriate **ISD** for a particular **CSM**.
* Establishing a standardized set of ISD keywords will make it easier for anyone consuming our **CSM's** to create proper **ISD's**.

# Proposed Keywords

The table below proposes a standard list of expected ISD keywords to be used by CSM plugins.

**This is a preliminary proposal, please review and comment.**

Note that "adapted from _param_" references MdisSensorModel member names.

| Keyword | Units | Description | Notes |
| --- | --- | --- | --- |
| BORESIGHT | vector | Boresight x,y,z vector | |
| DETECTOR_CENTER | pixels | Center of the detector | adapted from ccd_center |
| EPHEMERIS_TIME | ? | Ephemeris time of image | | [see NAIF](ftp://naif.jpl.nasa.gov/pub/naif/misc/toolkit_docs_N0062/Tutorials/pdf/individual_docs/17_time.pdf) |
| FOCAL_LENGTH | mm | Camera focal length | |
| FOCAL_LENGTH_EPSILON | mm | Degree of uncertainty related to focal length | |
| IFOV | degrees | Instantaneous field of view | |
| IMAGE_LINES | pixels | Number of lines in image | adapted from nlines |
| IMAGE_SAMPLES | pixels | Number of samples in image | adapted from nsamples |
| ITRANS_LINE | matrix | Transformation matrix from pixels (line) to image plane (y mm)
| ITRANS_SAMPLE | matrix | Transformation matrix from pixels (sample) to image plane (x mm)
| INSTRUMENT_ID | string | Name of the instrument/sensor | |
| OPTICAL_DISTORTION_X | matrix | Undistorted to distorted image plane | adapted from odt_x |
| OPTICAL_DISTORTION_Y | matrix | Undistorted to distorted image plane | adapted from odt_y |
| SPACECRAFT_NAME | string | Name of the spacecraft | |
| STARTING_DETECTOR_SAMPLE | pixels | Sample on detector where data starts |
| STARTING_DETECTOR_LINE | pixels | Line on detector where data starts | |
| TARGET_NAME | string | Name of target body | |
| TRANS_X | matrix | Transformation x coefficients from image plane (mm) to pixel coordinates |
| TRANS_Y | matrix |Transformation y coefficients from image plane (mm) to pixel coordinates |
| SENSOR_LOCATION_X | meters | X location of sensor in body-fixed frame | adapted from x_sensor_origin
| SENSOR_LOCATION_Y | meters | Y location of sensor in body-fixed frame | adapted from y_sensor_origin
| SENSOR_LOCATION_Z | meters | Z location of sensor in body-fixed frame | adapted from x_sensor_origin
| SENSOR_OMEGA | radians | Omega rotation | Where is origin of rotation? Sensor? Spacecraft?
| SENSOR_PHI | radians | Phi rotation |
| SENSOR_KAPPA | radians | Kappa rotation |


# Questions

* When should we separate vector component into individual keywords (e.g. SENSOR_OMEGA, SENSOR_PHI, SENSOR_KAPPA) vs. using keywords that store multiple values (e.g. OMEGA_PHI_KAPPA)?


# Example Standards
* Prefacing keywords with "STA_" if they are state strings.
* Prefacing parameters with "ISD_" if they are an part of an ISD object.
* All caps snake case.
* Be as verbose as possible; more descriptive.
* Examples:
   * Name of the Sensor Model
      * ISD_SENSOR_MODEL_NAME
   * Number of Lines in the image
      * ISD_NUMBER_OF_LINES
   * Number of Samples in the image
      * ISD_NUMBER_OF_SAMPLES
   * Number of Bands in the image
      * ISD_NUMBER_OF_BANDS
   * Type of Sensor
      * ISD_SENSOR_TYPE


# Example Keywords From Existing CSM's
Below are examples of keywords used in 4 different files: the Pinhole Sensor Model and its plugin, and the Line Scanner Sensor Model and its plugin.

The number of parameters used vary and the actual names of the parameters are often different for the same information. For example: **ISD_NUMBER_OF_LINES** -> **TOTAL_LINES**. Same data, different keyword.
Furthermore, there is no standard described in the _Community Sensor Model (CSM) Technical Requirements Document_.

## PinholePluginCSM302.cpp & PinholeSensorModelCSM302.cpp
This is a version 3 sensor.
Example of keywords from ISD object.
*   ISD_SENSOR_MODEL_NAME
*   ISD_LINE_PRINCIPAL_POINT_PIXELS
*   ISD_SAMPLE_PRINCIPAL_POINT_PIXELS
*   ISD_FOCAL_LENGTH_PIXELS
*   ISD_NUMBER_OF_LINES
*   ISD_NUMBER_OF_SAMPLES
*   ISD_SEMI_MAJOR_AXIS_METERS
*   ISD_SEMI_MINOR_AXIS_METERS
*   ISD_MIN_ELEVATION_METERS
*   ISD_MAX_ELEVATION_METERS
*   ISD_X_SENSOR_CURR_METERS
*   ISD_Y_SENSOR_CURR_METERS
*   ISD_Z_SENSOR_CURR_METERS
*   ISD_OMEGA_CURR_RADIANS
*   ISD_PHI_CURR_RADIANS
*   ISD_KAPPA_CURR_RADIANS
*   ISD_CURRENT_PARAMETER_COVARIANCE

## UsgsAstroLineScannerPlugin.cpp & UsgsAstroLineScannerSensorModel.cpp
This is a version 2 sensor.
Example of keywords from a model state string.
* STA_SENSOR_MODEL_NAME
* STA_IMAGE_IDENTIFIER
* STA_SENSOR_TYPE
* STA_TOTAL_LINES
* STA_TOTAL_SAMPLES
* STA_FULL_LINES
* STA_FULL_SAMPLES
* STA_OFFSET_LINES
* STA_OFFSET_SAMPLES
* STA_PLATFORM_FLAG
* STA_ABERR_FLAG
* STA_ATMREF_FLAG
* STA_INT_TIME
* STA_STARTING_EPHEMERIS_TIME
* STA_CENTER_EPHEMERIS_TIME
* STA_DETECTOR_SAMPLE_SUMMING
* STA_STARTING_SAMPLE
* STA_IK_CODE
* STA_FOCAL
* STA_ISIS_Z_DIRECTION
* STA_OPTICAL_DIST_COEF
* STA_I_TRANS_S
* STA_I_TRANS_L
* STA_DETECTOR_SAMPLE_ORIGIN
* STA_DETECTOR_LINE_ORIGIN
* STA_DETECTOR_LINE_OFFSET
* STA_MOUNTING_MATRIX
* STA_SEMI_MAJOR_AXIS
* STA_SEMI_MINOR_AXIS
* STA_ECC_SQUARE
* STA_REFERENCE_DATE_AND_TIME
* STA_PLATFORM_IDENTIFIER
* STA_SENSOR_IDENTIFIER
* STA_TRAJECTORY_IDENTIFIER
* STA_MIN_ELEVATION
* STA_MAX_ELEVATION
* STA_DT_EPHEM
* STA_T0_EPHEM
* STA_DT_QUAT
* STA_T0_QUAT
* STA_NUM_EPHEM
* STA_NUM_QUATERNIONS
* STA_EPHEM_PTS
* STA_EPHEM_RATES
* STA_QUATERNIONS
* STA_ORIGINAL_PARAMETER
* STA_CURRENT_PARAMETER
* STA_PARAMETER_TYPE
* STA_REFERENCE_POINT_XYZ
* STA_GSD
* STA_FLYING_HEIGHT
* STA_HALF_SWATH
* STA_HALF_TIME
* STA_ORIGINAL_COVARIANCE
* STA_CURRENT_COVARIANCE