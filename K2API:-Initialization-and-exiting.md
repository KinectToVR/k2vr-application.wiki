## Connecting to the server

The server driver is created with various pipe and semaphore names,<br>and when we're trying to connect to K2Server, we need to connect to the exact same ones.<br><br>
To initialize semaphores client-side, we want to call the following function:<br>
(Declaration: https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR_API/KinectToVR_API.h#L847)
```c++
ktvr::init_k2api()
```
This function should return ```0``` if the connection was successful or ```-1```: global error code<br>
when some unknown unexpected exception has occurred, or we couldn't connect to the server.<br>
If you've had problems with the connection, please check the server's log, it should say:
```log
Driver's networking server init code: 0
... (and then)
Server thread started
```

## Disconnecting from the server

When you're finished with the excecution, you may additionally cloase all WinAPI handles.<br>
If you don't do this, nothing should happen (unlike with ZMQ), but it is overly better to exit gracefully.<br>
When you're not calling ```K2API``` anymore, just call this function, and you should be able to properly exit.<br>
(Declaration: https://github.com/KinectToVR/k2vr-application/blob/master/KinectToVR_API/KinectToVR_API.h#L858)
```c++
ktvr::close_k2api()
```
This one should return ```0``` for success too, the same as the previous one.<br>
Now you're ready to be closing your app successfully!