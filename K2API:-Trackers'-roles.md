## Trackers' roles enumeration for OpenVR
Trackers' roles in OpenVR are presenting like this:
- "TrackerRole_Handed"
- "TrackerRole_LeftFoot"
- "TrackerRole_RightFoot"
- "TrackerRole_LeftShoulder"
- "TrackerRole_RightShoulder"
- "TrackerRole_LeftElbow"
- "TrackerRole_RightElbow"
- "TrackerRole_LeftKnee"
- "TrackerRole_RightKnee"
- "TrackerRole_Waist"
- "TrackerRole_Chest"
- "TrackerRole_Camera"
- "TrackerRole_Keyboard"

And the same goes for our custom tracker.<br>
(Actually, it will need a lowercase and underscore for formatting)<br>
When you're updating the tracker's data or creating a new tracker object,<br>
this will be available to set in ```role``` property.<br>
Be aware that every other string except those upper will lead to registering the tracker as handed.<br>

Due to current API construction, you cannot change the tracker's role or serial after adding<br>
it to OpenVR's device list, that is - activating it / setting it's ```state``` to ```true``` for the first time.<br>
In wiki examples we're using role ```None```, but actually it could be anything other than these described upper.