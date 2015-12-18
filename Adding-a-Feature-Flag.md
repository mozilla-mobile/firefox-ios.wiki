You're writing the next great feature for Firefox for iOS but you're not ready to show the world just yet? Consider wrapping the code with a feature flag to control when the feature becomes available. Here's a guide on how to setup a new feature flag to use for your feature.

### Quick Guide on our .xcconfig files

Under Client/Configuration you'll find the various configurations for our different release channels. The configurations are:

* **BaseConfig.xcconfig:** This configuration file is included in all of the others and contains the shared properties and defaults for every release channel. 
* **{Debug|FennecAurora|FennecNightly|Firefox}.xcconfig:** These files contain the specific overrides and properties for the release channel they are named after. For example, properties such as the display name and release channel are overriden to be specific to the release the configuration represents.
* **FeatureFlags.xcconfig:** This file contains a definition of all available feature flags you can toggle in the various build variants.

### Adding a New Feature Flag

1. Open up _Client/Configuration/FeatureFlags.xcconfig_ and add a new variable that will represent your feature flag. The name of the flag should be prefixed with _FEATURE__ and include a descriptive comment explaining what the feature is about. The variable should then be assigned the following: _-DMOZ_FEATURE_<YOU_FEATURE_NAME>_. This format is required so the swift compiler can recognize the custom variable.

2. To enable the feature, navigate to the release channel's .xcconfig that you want to enable the feature on, and locate the _MOZ_FEATURE_FLAGS_ variable. Here, append your newly-defined feature flag to the list of other flags. For example, if there is existing list with a feature flag for the login manager and your new feature flag is defined as _FEATURE_SUPER_SECRET_ the variable would look something like this: 
`MOZ_FEATURE_FLAGS = ${FEATURE_LOGIN_MANAGER} ${FEATURE_SUPER_SECRET}`

3. Lastly, to conditionally add/remove code paths for your feature, you would use preprocessor statements such as:

```swift
#if MOZ_FEATURE_SUPER_SECRET
// Feature-enabled code
#else
// Feature-disabled code
#endif
```