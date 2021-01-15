## Setup dependencies for later support
- Install vcpkg and its Visual Studio integration
```
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
./bootstrap-vcpkg.sh
./vcpkg integrate install
```

- Install needed libraries (You should choose one linking method for all packages,<br>
please use the driver with at least 6GB free space - boost is kinda huge)<br>
Please also see which version are you installing and is it compatible with the one described [here](https://github.com/KinectToVR/k2vr-application/blob/master/docs/K2API_example/external/K2API/VERSION)!
```
vcpkg install glm:x64-windows boost:x64-windows cppzmq:x64-windows
```

## Setup the OpenVR driver
If you didn't build and registered the driver yet, you may build it now ([See readme](https://github.com/KinectToVR/k2vr-application/blob/master/README.md))<br>
OR you can grab complete driver folder from [here](https://github.com/KinectToVR/k2vr-application/tree/master/docs) and:<br>
(Now you have 2 options, please use ONLY ONE of them)

A. ```
    cd [steamvr]/bin/win64
    ./vrpathreg adddriver [K2Driver]
    ```
    You will need to replace ```[steamvr]``` with the path where do you have your SteamVR installed <br>and replace ```[K2Driver]``` with your driver folder, let's say you may have it at ```C:/K2API_example/driver/KinectToVR```<br>
    Please also check if there isn't present any second driver with the name ```KinectToVR``` by ```./vrpathreg show```

B. Copy your driver folder, let's say you may have it at ```C:/K2API_example/driver/KinectToVR``` to ```[steamvr]/driver```, that is the path where do you have your SteamVR installed and drivers folder.

Now when you have registered your driver, you should see it in the SteamVR add-ons tab<br>
and inside the driver directory ```bin/win64```, should appear a log which will document all actions we've done with the driver.

## Setup the project
Get all project files from [here](https://github.com/KinectToVR/k2vr-application/tree/master/docs), they are inside the repository. <br>
(Same files you've downloaded for setting up the driver without building)<br>
Now, when you've installed all needed libraries and registered driver, <br>
you can finally get to build your first project using K2API!
- Simply open the ```K2API_example``` folder and open ```K2API_example.sln``` with your Visual Studio.<br>
Remember to set build to ```x64/Release``` (```Debug``` should work too) before building anything. <br>
You can change current build settings higher up, near to upper toolbar and ```Build``` menu.

- Now click ```Ctrl+B``` or ```Build Project``` and wait for the build to finish.<br>
When it's done, Visual Studio will copy everything you need to output directory (most likely ```x64/Release/```)<br>
You can run the program from the output directory, but it will close the console window otherwise,<br>
thanks to Visual Studio we can keep it by launching our app with ```Ctrl+F5``` or just ```F5``` to attach debugger too!

## Running the sample project and further research
When you've run the sample project and all commands have finished successfully, <br>
you should see the new tracker in your SteamVR devices tab and in the ```Manage Vive Trackers``` tab.<br>
New tracker should have serial ```/devices/KinectToVR/YunYunTrack``` and role hint ```TrackerRole_LeftFoot```,<br>
although role hint is not the tracker's role itself - that setting you should set manually this time.<br><br>
For further documentation please refer to ```KinectToVR_API.h``` and ```k2vr-application```'s wiki pages.<br>
I will try updating the wiki when I'm making bigger changes, but the best option is to ask on KinectToVR's Discord.<br>
Each function in the API is documented in the wiki with a prefix ```K2API:```.