# Assumed Knowledge
Before you read on, you should be familiar with Appium's [`DesiredCapabilities`](https://github.com/appium/appium/blob/master/docs/en/writing-running-appium/caps.md).

# Basic Happium Supported Capability JSON
The following snippet represents a "skeleton" capability - it does not contain any capability-specific information. It only illustrates the POTENTIAL attributes a capability can have:

```json
  "name": "",
  "supportedPlatform" : "",
  "required": false,
  "description": "",
  "acceptedValueType" : ""
```

* `name`
   - The name for the given DesiredCapability (e.g. "app")
* `supportedPlatform`
   - Can be `"ios"`, `"android"`, `"global`"
* `required`
   - Indicates whether this capability is typically required
   - "Typically" since there are some non-required capabilities that can be substituted out for some of the required ones
* `description`
   - Appium-provided description of the capability
* `acceptedValueType`
   - Indicates the types of values this capability accepts (I intend to add supporting classes later, but this proved to be too heavy to include in the same object)

# Built-In Capability Support
Though there is code in place to programmatically add capabilities, Happium provides a list of the bare-minimum capabilities that have proven to be the most useful for me:
1. `app`
2. `platformName`
3. `deviceName`
4. `udid`
5. `appActivity` (Android only)
6. `appPackage` (Android only)
7. `autoGrantPermissions` (Android only)
8. `bundleId` (iOS only)
9. `autoAcceptAlerts` (iOS only)