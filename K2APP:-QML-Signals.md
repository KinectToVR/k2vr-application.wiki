## How does QML communicate with C++ in KinectToVR-K2APP?

To get or set some property of a QML object, you can just use C++ Qt libraries,<br>
to find a QML object in a context, and then set or read its property.<br>
But what when you want to call some C++ function from QML? This is how it's done in K2APP.<br>

To call a C++ function from QML, I am using a class ```signalHandler```, registered in QML as ```_cppContext```.<br>
To send a single message, QML is going to call ```_cppContext.cppSlot("message")```, <br>
and to send a message with more than one argument, it will be ```_cppContext.multiCpp("message", "argument")```.<br>
The messages will be processed inside of file ```buttonHandlers.cpp```.<br>

And now, what if we wanted to get a return from C++ too? Like, skeleton state or something.<br>
This is the main reason for class ```getVariable``` to exist.<br>
Inside ```KinectToVR.cpp```, it will be registered as ```_get``` to QML.<br>
Then, for example; to get the flip state, we'll want to call ```_get.get("FLIP_SKELETON")```.<br>
Although, this function is returning an ```int```, so uhmmmm... we don't need to cast from string, yeah?