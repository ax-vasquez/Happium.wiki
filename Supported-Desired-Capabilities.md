# THIS IS CHANGING

# Assumed Knowledge
Before you read on, you should be familiar with Appium's [`DesiredCapabilities`](https://github.com/appium/appium/blob/master/docs/en/writing-running-appium/caps.md).

# Basic Happium Supported Capability JSON
The following snippet represents a "skeleton" capability - it does not contain any capability-specific information. It only illustrates the POTENTIAL attributes a capability can have:

```json
  "capability_name": "",
  "supported_platform" : "",
  "required_capability": false,
  "description": "",
  "accepted_values" : {
    "type": ""
  },
  "usage_tips": [
    ""
  ],
  "alternate_capabilities": {
    "ios": [
      ""
    ],
    "android": [
      ""
    ],
    "global": [
      ""
    ]
  },
  "dependent_capabilities": [
    ""
  ]
```

* `capability_name`
   - The name for the given DesiredCapability (e.g. "app")
* `supported_platform`
   - Can be `"ios"`, `"android"`, `"global`"
* `required_capability`
   - Indicates whether this capability is typically required
   - "Typically" since there are some non-required capabilities that can be substituted out for some of the required ones
* `description`
   - Appium-provided description of the capability
* `accepted_values`
   - Nested JsonObject that's used to set the type of values this capability takes
   - Possible types are `"string"`, `"url"`, `"boolean"` and `"list_option"`
       - `"url"` is simply a string in the format of a URL - best not to store an actual URL object here
       - `"list_option"` indicates this capability accepts from a list of pre-determined values
            - `accepted_value` object for capabilities that accept these value types should also contain a list of the possible values
* `usage_tips`
   - Use this array to provide tips on how to use this capability
   - Also a good idea to add observations to these tips so that all working with Happium are also aware
* `alternate_capabilites`
   - This is attribute may be empty if not applicable
   - Indicates which capabilities can be used INSTEAD of this capability (to achieve a similar result)
      - e.g. Switching out the `app` capability for `bundleId` + `udid` (on iOS) or for `appPackage` + `appActivity` + `udid` (on Android)
   - If this attribute exists, it should have two nested arrays; one for iOS alternate capabilities and the other for Android
* `dependent_capabilities`
   - This is attribute may be empty if not applicable
   - Indicates the other capabilities that must also be enabled in order for this capability to work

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