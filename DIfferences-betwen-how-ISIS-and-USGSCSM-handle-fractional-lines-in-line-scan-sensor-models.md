# What's going on?

While comparing ALE/USGSCSM and ISIS sensor models for LRO NAC, MRO CTX, Kaguya TC, and MEX HRSC; we found that ISIS and USGSCSM handle fractional lines differently! The following explains how each piece of software works and then what that means at a higher level.

## USGSCSM

In the USGSCSM Line Scan Sensor Model, we assume that each line was exposed a single point in time. That means the exterior orientation of the sensor for line 1.2 and line 1.8 are the same. If the sensor is located at (1200, 239, 2954) for line 1.2, sample 1; then the sensor is also located at (1200, 239, 2954) for line 1.8, sample 1. If you plot the image time vs the line, you will get a stair-step function.

Different fractional lines are mapped to different down-track coordinates in the focal plane. If line 1.2, sample 1 maps to (0.02, 0.1) on the focal plane; then, line 1.8, sample 1 may map to (0.08, 0.1) on the focal plane.

## ISIS

In the ISIS line scan and variable rate line scan sensor models, we do not assume that each line was exposed a single point in time. That means the exterior orientation of the sensor for line 1.2 and line 1.8 are the not same. If the sensor is located at (1200, 239, 2954) for line 1.2, sample 1; then the sensor may be located at (1292, 245, 2960) for line 1.8, sample 1. If you plot the image time vs the line, you will get a linear or piecewise-linear function.

Different fractional lines are mapped to the same down-track coordinates in the focal plane. If line 1.2, sample 1 maps to (0.05, 0.1) on the focal plane; then, line 1.8, sample 1 will also map to (0.05, 0.1) on the focal plane.

## Image Time vs Image Line

![](image/isis_v_usgscsm_time.png)

## Why This Is a Small Difference
