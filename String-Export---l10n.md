- vnc to L10N machine: vnc://208.52.161.194. This has Xcode 8 which is needed (why?) to do the export process
- checkout https://github.com/mozilla-mobile/ios-l10n-scripts.git 
- ios-l10n-scripts/export-locales-firefox.sh (this checks out firefoxios-l10n)
- do a PR for changes to firefoxios-l10n - https://github.com/mozilla-l10n/firefoxios-l10n

While in the box: 
rm -rf /firefoxios-l10n