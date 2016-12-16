When you create a device you also provide a configuration. Here are the possible vales that you can change: 

```c#
/// <summary>
/// Gets or sets the path to adb.exe
/// </summary>
public string AdbPath { get; set; }

/// <summary>
/// Gets or sets the serial of device under test.
/// </summary>
public string Serial { get; set; }

/// <summary>
/// Gets or sets a value indicating whether we should install
/// server and help apks at startup.
/// </summary>
public bool ShouldInstallApk { get; set; }

/// <summary>
/// Gets or sets the path to the server apk
/// </summary>
public string ServerApkPath { get; set; }

/// <summary>
/// Gets or sets the path to the helper apk
/// </summary>
public string HelperApkPath { get; set; }

/// <summary>
/// Gets or sets the local port to the device
/// </summary>
public int Port { get; set; }
```

## Default values 

* **AdbPath** - Empty, we assume you have adb in your environment variables
* **Serial** - Empty, we assume you only have one device connected to the computer. 
* **ShouldInstallApk** - True 
* **Server/Helper apk path** - Your bin/apk directory
* **Port** - 9008
