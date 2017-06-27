You can run multiple devices on the same machine by edit the configuration file (need to specify serial and different ports): 

```c#
var firstDevice = new AndroidDevice(new DeviceConfiguration { Serial = "..", Port = 9008 });
var secondDevice = new AndroidDevice(new DeviceConfiguration { Serial = "..", Port = 9009 });
```