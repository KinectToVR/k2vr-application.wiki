## Overview

K2STracker class is an extension of the K2TrackerBase class and includes various great methods<br>
to make interfacing with K2API easier and faster.

Source: https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR/K2STracker.cpp<br>
Header: https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR/K2STracker.h

## Filters

There are various filtering options available for positions and orientations:
```c++
// https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR/K2STracker.h

/* tracking filter option enumeration for getting it easier */
enum positionTrackingFilterOptions
{
	t_PositionTrackingFilter_LERP, // Interpolation
	t_PositionTrackingFilter_LowPass, // Low pass filter
	t_PositionTrackingFilter_Kalman, // Extended Kalman
	t_NoPositionTrackingFilter // Filter Off
};

/* tracking filter option enumeration for getting it easier */
enum orientationTrackingFilterOptions
{
	t_OrientationTrackingFilter_SLERP, // Spherical interpolation
	t_OrientationTrackingFilter_SLERP_Slow, // Spherical interpolation, but slower
	t_NoOrientationTrackingFilter // Filter Off
};
```
After initializing filters, you may update them and grab filtered poses and orientations:

KTVR inits filters [here](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectToVR.cpp#L636), updates them [here](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L933) and grabs positions from them [here](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L970).
```c++
// Tracker object
auto tracker = K2STracker();

// Init filters
tracker.initAllFilters();

// Update position filters
tracker.updatePositionFilters();

// Update ori filters
tracker.updateOrientationFilters();

// Grab filtered tracker base (ID, pos, ori)
tracker.getTrackerBase(pos_filter, ori_filter);
```

## Calibrated position

You may also [automagically](https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR/K2STracker.h#L147) compose calibrated poses inside the tracker, [as the KTVR does](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L975):
```c++
// Grab filtered calibrated tracker base (ID, pos, ori)
tracker.getTrackerBase(
	calibration_rotation,
	calibration_translation,
	calibration_origin,
	pos_filter, ori_filter
);
```

## Pushing positions & orientations

Both K2Trackers and their filters are using internal cached positions (and orientations) <br>
and updating them with the newly pushed ones, though for filters - not directly.<br>
To update K2STracker's position or orientation, do the same as with K2TrackerBase:
```c++
// https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L940
tracker.pose.orientation = ktvr::quaternion_normal(waist_tracker_rot);

// https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L882
tracker.pose.position = waist_raw_pose;
```

## Offsets

Additionally, K2STrackers accept internal offsets, which are independent from calibration and filters.
```c++
// https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L891

tracker.positionOffset.x() = manual_offsets[0][2].v[0];
tracker.positionOffset.y() = manual_offsets[0][2].v[1];
tracker.positionOffset.z() = manual_offsets[0][2].v[2];
```

## Dependencies

K2STracker may be serialized via boost and saved as XML for later.<br>
The header file will need K2API and [2 other](https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR/K2STracker.h#L3) files from K2APP.