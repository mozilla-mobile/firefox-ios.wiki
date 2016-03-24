## Pre-Build Checklist

1. Have we enabled all the features for this release in `AppConstants.swift`
2. Have we put in the right environment for *Adjust* in the `Firefox.xcconfig`
3. Have we updated the build number and version in `BaseConfig.xcconfig`
4. Have we run `import-locales.sh` with the `--release` option
5. Have we updated the What's New URL (`new-ios-X0`) in `BrowserViewController.swift` - Needs better mechanism

## Post-Build Checklist

Upload a build to iTunes Connect and make it available as an *Internal TestFlight Build*. Then check the following:

1. Install the current App Store version and login to sync. Upgrade to the *Internal Testflight Build*. Make sure the upgrade works.
2. Go into settings and make sure this is the correct build
3. Switch languages and make sure we included the locales
