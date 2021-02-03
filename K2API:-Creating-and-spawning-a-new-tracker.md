## Creating a new tracker with K2Objects::K2TrackerBase

You're now ready to create and connect your fist tracker with K2API!<br>
You should create a new K2Objects::K2TrackerBase or use its constructor.
```c++
K2Objects::K2TrackerBase base_tracker;
```
This one will create us a tracker with empty serial, role and 0 position and orientation.<br>
Although, if you want to create nonepmty tracker you can do:
```c++
K2Objects::K2TrackerBase base_tracker(
		K2Objects::K2TrackerPose(
			glm::quat(glm::vec3(glm::radians(90), 0, 0)), 
			glm::vec3(1, 0, 1)), 
		K2Objects::K2TrackerData(
			"/devices/Trackeror2000/YunYunTracker", 
			Tracker_Handed));
```
This tracker will be turned +90 degrees up-down and one meter to the side + one meter to the front.<br>
Furthermore, we gave it a superior serial number and role ```Tracker_Handed```! And all this just at the construction.<br>
(You can also not be constructing an object like that and pass tracker right to the creating function - see lower)

## Adding new tracker to SteamVR

When you finally have your tracker object, you can add it to the trackers poll.<br>
Simply call this, and K2Driver will register it right away inside itself.
```c++
k2_api::add_tracker(base_tracker);
```
Remember to grab the output from this function, it's our new tracker's id!<br>
You can also add the new tracker all alone without the tracker object, <br>
let's assume you want to add the previous ```YunYunTracker``` just by itself, <br>
without creating an additional object.
```c++
k2_api::add_tracker(
    K2Objects::K2TrackerBase(
		K2Objects::K2TrackerPose(
			glm::quat(glm::vec3(glm::radians(90), 0, 0)), 
			glm::vec3(1, 0, 1)), 
		K2Objects::K2TrackerData(
			"/devices/Trackeror2000/YunYunTracker", 
			Tracker_Handed)));
```
Yeah, we've just done the same but without creating another const object you won't use later.<br>
(Actually, you can use it for initializing multiple trackers, and it's kinda useful for maintaining more than one tracker.<br>
For example, you can create a poll of trackers and call update functions just referring to those objects<br>
 while updating them somewhere in the background, that may be kind of useful later, huh?)<br><br>
 Tracker's id will be greater than ```-1``` when it was successfully added.<br>
 When you've tried to add a tracker with the same serial number, <br>
 it would be rejected and the function would return ```-1``` to you.<br><br>
If everything went okay, the server should output something like this in its log:
```log
New tracker added! Serial: /devices/Trackeror2000/YunYunTracker Role: TrackerRole_Handed
```

 ## Activating the tracker

 Yay! You've just added a new tracker. Beautiful, isn't it? NO - you can't even see it right now...<br>
 The first time you're activating a tracker, K2Driver automatically adds it to SteamVR's device list.<br>
To activate your tracker you'll need its id, which you have grabbed at its construction.
```c++
k2_api::connect_tracker(tracker_id);
```
This function should return ```true``` if the operation was successful or ```false``` if it has failed.<br>
Now your tracker is visible and ~~fully exposed~~ running the update thread in the background.<br><br>
If everything went okay, the server should output something like this in its log:
```log
Tracker id: 0 state has been set to: 1
```