## Initializer

KTVR initializes the API semaphores and pipes here, then tests connection and updates the label.

https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectToVR.cpp#L660

## Adder / Downloader

We're using prepended trackers, although there is a whole adder script commented out.

https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectToVR.cpp#L717

## Spawner

Here, we're spawning default trackers based off on if they are enabled.<br>
If a tracker is enabled but turned off, it will be added and then turned off.

https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectToVR.cpp#L1159

## Pose grabber

We're grabbing poses from Kinects in Kinect Handlers.<br>
They are pushing internal positions and orinatations onto the shared objects KinectSettings namespace.<br>
As for PSMS, it's happening internally inside the static KTVR lib.

V1: https://github.com/KinectToVR/KinectToVR/blob/experiments/KinectV1Process/KinectV1Handler.cpp#L386

V2: https://github.com/KinectToVR/KinectToVR/blob/experiments/KinectV2Process/KinectV2Handler.cpp#L477

PSMS: https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/inc/PSMoveHandler.h#L898

Rainbow flash in PSMS: <br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/inc/PSMoveHandler.h#L939<br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/inc/PSMoveHandler.h#L89

## Calibrator

Calibration takes place inside the GuiHandler.h:<br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/inc/GUIHandler.h#L1309

Values are later parsed inside the updater, expcalib is the auto calibration.

## Updater

Both Kinects need to be updated inside the main loop, [here](https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectToVR.cpp#L1072).

Poses are pushed via K2PAI to the server inside the IPC thread, which is run via fire-and-forget.<br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L963

## Refresher

If tracking is paused, trackers need to be refreshed not to go into sleep mode, this is done here:<br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L1036

Tracker states are updated independently, here:<br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/KinectSettings.cpp#L1058

## Restarter

If trackers configuration has changed and SteamVR needs to be restarted, a restart request is called from here:<br>
https://github.com/KinectToVR/KinectToVR/blob/experiments/SFMLProject/inc/GUIHandler.h#L1207