## Faster, or safer calls?

In K2PAI, you may request a function not to return anything.<br>
Instead, it will shove an std::monostate up to you.<br>

The code in K2API: https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR_API/KinectToVR_API.h#L1005<br>
As you may see, it is conditional based on either if you want the reply or not.<br>
Also, [the server will not construct a reply if asked not to](https://github.com/KinectToVR/k2vr-application/blob/master/driver_KinectToVR/K2ServerDriver.cpp#L510).

This may make the whole operation easier and faster.<br>
By default, everything will return, until asked not to.

You can find a sample in KTVR:<br>
[This](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectToVR.cpp#L1176) will return success? whereas [this](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L974) won't, and will be nearly 2 times faster. (still ~1ms or so)
```c++
// KinectSettings.cpp#L974 920dc87@experiments
ktvr::update_tracker_pose<false>(
	trackerVector.at(0).getTrackerBase
	(
		calibration_rotation,
		calibration_translation,
		calibration_origin,
		posOption, t_NoOrientationTrackingFilter
	));
```

Note that if something fails, you won't be noticed about it in any place other than the server's log file.