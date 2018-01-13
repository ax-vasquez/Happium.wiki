This article reviews the functionality currently planned to be implemented in Happium (if not already implemented). Refer to this page if you need to revisit how this application should be implemented. *Please note that since Happium is still under active development, this architecture may change slightly, though any changes should not be drastic. I will be sure to denote where changes have taken place, and when*.

# What is Happium's Goal?
As with every application, you should be familiar with the exact purpose the application provides in order to get the most out of it. To get you started, let me tell you what Happium IS NOT:
   1. Happium IS NOT a complete test automation solution
   2. Happium WILL NOT work without at least some configuration
   3. Happium IS NOT Appium (nor are we affiliated with Appium)
   4. Happium DOES NOT "hold your hand" when implementing - that's what the documentation is for!

## Not a Complete Automation Solution?
Happium is listed as an "Appium test automation" framework, so what gives with the "not a complete test automation solution"? Well, Appium is driven by the Selenium framework, which is used to automated web browser testing. This means that, technically, Happium could also support Selenium by extension. However, Happium does not have infrastructure in place to support this internally. *Happium is only currently capable of automating MOBILE test suites*. This may seem limiting, but it was done so that I could focus on ensuring the Mobile test automation could be "dropped in" on ANY given workflow. So:
   * Though Happium is not a COMPLETE test automation solution, it's limited initial scope enables it to be dropped in to any workflow (*even workflows that previously had no form of test automation*)

## Configuration Requirements
Happium does a lot for you, but it does require some initial setup to work properly. 

< Add Link to Environment Setup>

### Workflow Implementation
Now that you have your host system configured, take a moment to understand the following elements in a typical Happium application setup:
   1. Eureka Service Registry
       - The Eureka Service Registry is the central application manager
       - The use of a Service Registry enables dynamically-scaling your Happium application based on your needs
   2. Payload Reactor Client Service
       - Exists in the form of an internal endpoint that accepts POST HTTP requests
       - This is where all generated Happium payloads should be sent
       - This service consumes incoming Happium payloads and performs basic validation
            - This service only cares that there is at least a `desired_capabilities` attribute and an `instructions` attribute
   3. Android Device Manager Client Service
       - Exists in the form an internal endpoint that accepts GET HTTP requests
       - This service monitors all registered host machines for connected Android Devices - each connection event (disconnect or connect) refreshes the local table of devices
       - This service is used to make it much easier to start up an Appium test session using a real device
       - (Future) To facilitate distributed environments, I will implement some way of managing composite Android Device tables
           - The idea behind this is to allow implementing parties to configure how the device table(s) are populated (larger Happium setups would likely have too much latency to ensure a centrally-located table is always up to date)
   4. (Future) iOS Device Manager Client Service
       - This is not yet implemented, but will be similar to the Android Device Manager Client Service
       - iOS poses a limitation that Android does not - iOS devices can only be tested on-at-a-time per Mac
          - This is because iOS relies on the XCUItest automation framework provided by Xcode - Xcode only supports connecting to a single device at a time
       - The solution to this is two fold:
            1. Use the `Xcode` command line tools instead of full Xcode app (less resource consumption this way)
            2. Virtualize Mac instances based on how many devices are connected
       - Naturally, this feature will take some time to develop as I do not have the resources at hand to work on this
       - So, for now, iOS Device Manager Client service is not implemented
   5. Supported Desired Capability Client Service
       - Appium is a HUGE framework, so it goes without saying that some of the features they offer are not as well-documented as some would like
       - I have implemented a service that serves up all currently-supported Desired Capabilities
            - All "Currently Supported" means is "whatever capabilities you have saved to the supported capabilities table"
            - By default, Happium specifies a small set of pre-defined capabilities [which can be read about here](https://github.com/ax-vasquez/Happium/wiki/Supported-Desired-Capabilities)
       - Additionally, this service's endpoint also accepts POST HTTP requests to add more Desired Capabilities later on (though you probably won't need to do this in most cases)

## Change Log
I will add a note for each change to the Happium Architecture (if any).