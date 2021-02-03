## Updating tracker's position (Directly and with K2TrackerBase object)
After you have successfully created and connected your tracker, you're ready to update its position.<br>
You can either create a new pose object or just cast one at the function all.<br>
```c++
k2_api::update_tracker_pose(id,
		K2Objects::K2TrackerPose( // Constructed at the call itself
			glm::quat(glm::vec3(0.f, glm::radians(90.f), 0.f)),
			glm::vec3(1.f, 1.f, 0.f)));
```
This function will return the tracker's id if it was successful or -1 for failure.<br>
As said before, you can also construct some object to update the tracker later:
```c++
auto pose = K2Objects::K2TrackerPose(
    glm::quat(glm::vec3(0.f, glm::radians(90.f), 0.f)), // Orienatation
    glm::vec3(1.f, 1.f, 0.f)); // Position

k2_api::update_tracker_pose(id, pose); // Now update
```
Anyway, you can also create a ```K2Objects::K2TrackerBase``` and overwrite its internal position and orientation,<br>
and when needed you can poll data from it, straight to the function call.
```c++
auto tracker = K2Objects::K2TrackerBase();

// Some time later
tracker.pose.position = glm::vec3(1.f, 1.f, 0.f);
tracker.pose.orientation = 
    glm::quat(glm::vec3(0.f, glm::radians(90.f), 0.f));

// Some time later
k2_api::update_tracker_pose(id, tracker.pose);
```
At the end, you can also construct a ```K2Objects::K2PosePacket``` and give it a time offset in which the tracker should update.<br>
```c++
K2Objects::K2PosePacket packet;
packet.orientation = glm::quat(1.f, 0.f, 0.f, 0.f);
packet.position = glm::vec3(0.f, 0.f, 0.f);
packet.millisFromNow = 1000;
```
Here, after calling ```k2_api::update_tracker_pose```, the tracker will update its pose right after waiting 1000 milliseconds.

## Updating tracker's data (Directly and with K2TrackerBase object)
After you have successfully created your tracker, you're ready to update its data.<br>
You can either create a new data object or just cast one at the function all.<br>
Although, you can only do this until you spawn your new tracker by setting its state to ```true```!
```c++
k2_api::update_tracker_data(id,
		K2Objects::K2TrackerData( // Constructed at the call itself
			"/devices/Trackeror2000/YunYunTracker", 
			Tracker_Handed));
```
This function will return the tracker's id if it was successful or -1 for failure.<br>
As said before, you can also construct some object to update the tracker later:
```c++
auto data = K2Objects::K2TrackerData(
			"/devices/Trackeror2000/YunYunTracker", // Serial
			Tracker_Handed); // Tracker's role, see other pages

k2_api::update_tracker_data(id, data); // Now update
```
Anyway, you can also create a ```K2Objects::K2TrackerBase``` and overwrite its internal data,<br>
and when needed you can poll data from it, straight to the function call.
```c++
auto tracker = K2Objects::K2TrackerBase();

// Some time later
tracker.data.serial = "/devices/Trackeror2000/YunYunTracker";
tracker.data.role = Tracker_Handed;

// Some time later
k2_api::update_tracker_data(id, tracker.data);
```
At the end, you can also construct a ```K2Objects::K2DataPacket``` and give it a time offset in which the tracker should update.<br>
```c++
K2Objects::K2DataPacket packet;
packet.serial = "/devices/Trackeror2000/YunYunTracker";
packet.role = Tracker_Handed;
packet.millisFromNow = 1000;
```
Here, after calling ```k2_api::update_tracker_data```, the tracker will update its data right after waiting 1000 milliseconds.