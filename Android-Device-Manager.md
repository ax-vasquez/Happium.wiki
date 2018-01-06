Happium contains a sub-module, `android-device-manager-client-service`, that monitors all Android devices currently connected to host machine(s). This module is a `Eureka` client that registers as a microservice to the `eureka-registry-service`.

# How it Works
This service is driven by the `Jadb` library (https://github.com/vidstige/jadb), which is used to maintain and monitor all devices connected to the host machine. As a microservices application, Happium facilitates registering multiple android manager service instances to the same eureka service registry - this is to enable using multiple different host computers for the same parent application - useful when you need more USB ports than one host machine allows.

Specifically, Happium utilizes the `DeviceWatcher` class from `Jadb` to monitor the connected devices. This class fires an `onDetect` event each time an Android device is connected, disconnected or if the connection type was changed (for example, you can toggle the USB connection type used on the Galaxy S8 when connected to a PC - each toggle fires `onDetect`). The list of devices returned by this listener is the list of all currently-connected android devices.

# Internal API
The devices stored in the local database are accessible via an internal API. In the current implementation, this means that all devices in the table are sent to the defined URL as a list of JSON objects like so:

![deviceFeed](https://image.ibb.co/iqpjGb/sample_Device_Feed.png)

## How to Use Device Feed
The attributes sent to this feed are all that's required when it comes to creating a valid Appium `DesiredCapabilities` object. The intention of this feature is to enable integration to a third-party platform, such as a Company QA Testing Dashboard. The third-party is responsible for creating valid `DesiredCapabilities` objects using the connected device feed (it takes the guesswork out of which device-specific capabilities should be used for any given scenario). 

### Third-Party Responsibilities
A third-party that is implementing the Happium platform has two main tasks:
1. Provide host machine(s) to deploy android device manager service to (as well as devices to connect to it/them)
2. Create and emit a valid JSON payload with properly-configured `DesiredCapabilities` to the main Happium service
      - NOTE!!! Third party is also responsible for creating test suites and implementing custom logic on how to handle the custom suites - however, the details of such an implementation vary wildly, so it's beyond the scope of this documentation

The `android-device-manager-client-service` is part of the second task. Configuring `DesiredCapabilities` for real devices is a tedious task to do manually; this service speeds up the process by automatically locating the only attributes needed for configuring `DesiredCapabilities` objects for real devices. There is, however, one additional attribute that IS NOT used for creating `DesiredCapabilities` objects. That attribute, `inUse`, signals whether the device is currently in-use by an Appium session - if this value is true, it cannot host another Appium session until it has been released from the previous session. Use the `inUse` flag in a third-party implementation - e.g. use this flag to show/hide device in a UI list to control when a user can select it for testing.