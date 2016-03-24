
1. Have we enabled all the features for this release in `AppConstants.swift`
2. Have we put in the right environment for *Adjust* in the `Firefox.xcconfig`
3. Have we updated the build number and version in `BaseConfig.xcconfig`
4. Have we run `import-locales.sh` with the `--release` option
5. Have we updated the What's New URL (`new-ios-X0`) in `BrowserViewController.swift` - Needs better mechanism

