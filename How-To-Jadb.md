You can find out more about the `Jadb` library here: https://github.com/vidstige/jadb (though there is not much documentation there)

*This guide is by no means meant as a comprehensive guide on how to use `Jadb`. The only topics from `Jadb` covered in this article are the concepts employed by Happium.*

# Pre-Requisites
`Jadb` does not work "out-of-the-box" - before using it, you must do the following:
   1. [Download the Android SDK](https://developer.android.com/studio/index.html)
       - You can download the SDK direct, or you can install Android Studio (if you don't already have it) and download the SDK through that
   2. `ANDROID_HOME` user variable has been set to `..\Android\SDK`
       - Must also add `..\Android\SDK\tools\` to system PATH variable
       - Must also add `..\Android\SDK\platform-tools\` to system PATH variable
   3. `adb` server is started on host machine
       - If not, Happium will return `Connection Refused` errors since `Jadb` cannot connect to `adb` server
       - You can start the `adb` server simply by entering the command `adb devices` in the command line/terminal
          - This automatically starts the `adb` server if not already running

# Connected Device Monitoring
Happium features a connected Android device live-feed in the form of a rudimentary internal API (located, by default, at `http://localhost:8001/android_devices`). This feed is maintained by a listener class provided by `Jadb`, `DeviceDetectionListener`, which monitors the host machine for Android device connection events (connect or disconnect). 

In Happium, each connection event triggers the application to drop all entries previously in the connected device table before being re-populated by the list returned from the connection event.

## Device Monitor `onDetect()` Implementation - `AndroidConnectionListenerService`
```java
    @Override
    public void onDetect(List<JadbDevice> connectedJadbDevices) {
        androidDeviceCrudRepository.deleteAll();
        for (JadbDevice jadbDevice: connectedJadbDevices) {
            AndroidDevice androidDevice;
            try {
                androidDevice = new AndroidDevice( new PropertyManager( jadbDevice ).getprop() );
                androidDeviceCrudRepository.save( androidDevice );
            } catch (IOException | JadbException e) {
                e.printStackTrace();
            }
        }
    }
```

- The code above is the current implementation used by Happium to maintain an accurate device feed
- All entries previously in the table must be dropped prior to re-populating the table
   - This is due to potentially-unexpected detection events firing before `onDetect` has a chance to finish executing
   - This happens frequently due to background connection processes that occur immediately after connecting some devices (for example, the Galaxy S8 allows you to change the connection type and each change fires `onDetect()` twice - once for disconnecting the previous connection type and once more for connecting the new connection type) - as such, simply dropping the table contents `onDetect()` ended up being the most reliable solution
- The code `new PropertyManager( jadbDevice ).getProp()` is VERY important to Happium - this command returns a `Map` object of ALL device properties returned from the `adb shell` command `getprop`.
    - Though all properties are returned, Happium is only concerned with the `serial` and the `model` properties
        - You can modify what properties are saved by extending the `AndroidDevice` entity object, but doing so will also require adjustments to the database logic