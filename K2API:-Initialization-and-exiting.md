## Connecting to the server

The server driver is created at localhost port 7135, and when we're trying to connect to K2Server, <br>
we need to connect to the exact same port. It is needed for communication.
```c++
k2_api::init_socket(7135)
```
This function should return ```0``` if the connection was successful or (probably) ```-1``` :global error code<br>
when some unknown unexpected exception has occurred, or we couldn't connect to the server.<br>
If you've had problems with the connection, please check the server's log, it should say:
```log
Driver's networking server init code: 0
... (and then)
Server thread started
```

## Disconnecting from the server

Always remember to disconnect from the server at the end of execution!<br>
Otherwise, your app is gonna crash due to ```ZMQ``` on Windows nature.<br>
When you're not calling ```K2API``` anymore, just call this function, and you should be able to properly exit.
```c++
k2_api::close_socket()
```
This one should return ```0``` for success too, the same as the previous one.<br>
Now you're ready to be closing your app successfully!