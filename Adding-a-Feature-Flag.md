You're writing the next great feature for Firefox for iOS you're but not ready to show the world just yet? Consider wrapping the code with a feature flag to control when the feature becomes available. Here's a guide on how to setup a new feature flag to use for your feature.

### Quick Guide on our .xcconfig files

Under Client/Configuration you'll find the various configurations for our different release channels. The configurations are:

* BaseConfig.xcconfig: This configuration file is included in all of the others and contains the shared properties and defaults for every release channel. 
* {Debug|FennecAurora|FennecNightly|Firefox}.xcconfig: These files contain the specific overrides and properties for the release channel they are named after. For example, properties such as the display name and release channel are overriden to be specific to the release the configuration represents.

### Adding a New Feature Flag

1. Open up Client/Configuration/BaseConfig.xcconfig and add a new variable that will represent your feature flag. The name of the flag should be prefixed with MOZ_FEATURE_ and include a descriptive comment explaining what the feature is about. Set the value of this property to 0 (not enabled).

2. Navigate to your Client project file settings [1] and select the Client project from the right [2]. In the search field, type 'Preprocessor Macro' [3]. This will filter the build settings to show our defined preprocessor macros. For each of the various build configurations {Debug|FennecAurora|FennecNightly|Firefox}, add a new entry for your feature flag and have it point to .xcconfig defined variable [4]. For more information, see the screenshot below:

This will allow the use of #if macros within the code so you can conditional out paths of code that pertain to the feature you want to control.

3. To enable the feature, navigate to the release channel's .xcconfig that you want to enable the feature on, override the feature flag, and set the value to 1 (enabled). By default, the feature flag you defined in BaseConfig.xcconfig sets the feature flag to 0 (not enabled) and by overriding it in release channel's .xcconfig file, this will allow the flag to propagate to the macros you used within your code to section of your feature code.