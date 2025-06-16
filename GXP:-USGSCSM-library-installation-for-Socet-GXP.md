For current recommended usgscsm (release 1.6.0), use DLL build version ([0.1.579 zipped](https://asc-pds-services.s3.us-west-2.amazonaws.com/pigpen/CSM_stereo_testing_sets/current_usgscsm_buildForGXP/usgscsm0.1.579.zip))

***

For now use the links above, but in generally you can follow the links to the latest version (below).

Follow the links in the next two images to find the latest usgscsm library builds for SocetGXP from: https://github.com/USGS-Astrogeology/usgscsm

download both *.dlls into PATH\SOCET GXP 4.4.X\bin\smplugins\csmplugins\3.0.3\
generally PATH is C:\Program Files\BAE SYSTEMS\

Tip: I like to place the build version name from the download page (top, right side) into the usgscsm.dll name. This means when saving, rename file to 
usgscsm.0.1.376.dll  (don't rename the ale.dll file).

To clean up old camera model library, you will also need to move the file GxpAstro*.dll from this directory also. This is the original camera model ported from SocetSET and is outdated. This is optional but recommended.

Image 1 showing GitHub tips to find latest usgscsm library files for Socet GXP:
https://1drv.ms/u/s!AvjktWYZfSNqgvUtFyLc7IOHyGEsog?e=W1mX6R

Image 2 showing dlls files for download:      
https://1drv.ms/u/s!AvjktWYZfSNqgvUubq99WqrAHi81rA?e=pjf74l
***
You will find prepared stereo-pairs for testing here:     
https://github.com/USGS-Astrogeology/usgscsm/wiki/CSM-Stereo-Testing-Examples