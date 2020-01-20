## In BuddyBuild, for an ITC build:
- Set schemes to Firefox / Firefox Beta
- enable: build for archive
- disable: only run tests
- optional: disable tests
- In `Deployments` tab, deploy the current branch to Apple
 
## Git and source changes
- Create new vXX.x branch
- Update <string>18.0</string> (for whatever original version) everywhere. (We should more formally define this)
- Update Client/Info.plist MozWhatsNewTopic
- Update buddybuild_prebuild.sh uses of SENTRY_DSN_BETA_XXX (Why? We should stop this step)

## Sentry
- Create new product, like firefox-ios-200 for v20.0
- Grab the private DSN URL from that product, add it to BuddyBuild env for SENTRY_DSN_BETA_XXX

## App Store Connect
- Ensure release is set to use a 7-day rollout
- Copy translations from SUMO what's new for a given version.

# Old Info:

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
