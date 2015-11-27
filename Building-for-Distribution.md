Building for Distribution
=========================


## Building Using Fastlane
========================

If you are performing an aurora or l10n build you may wish to use fastlane to do the work for you. You can run fastlane from the root directory of your firefox-ios repository folder.

Running this command will create an ipa and symbols and store them in a `builds` directory in the root of you firefox-ios repository folder

```
% git checkout master
% git fetch
% git pull
% ./checkout.sh
% fastlane <aurora|l10n> build:<build-number> version:<version-number> localise:true username:<apple-id>
% git push --set-upstream origin builds/<build-name>
```

## Building Manually
==================

Prepare a Python virtualenv, which is needed for the l10n scripts.

The only Python module needed is `lxml`. If you can install it system-wide outside of a virtualenv then that will also work fine.

```
% virtualenv ~/env
% source ~/env/bin/activate
% brew install libxml2
% STATIC_DEPS=true pip install lxml
```

If lxml fails to install with errors about `libxml(2)` then you need to install the Xcode command line tools first. And maybe run `xcode-select -s /Applications/Xcode.app` to point things to the right spot.

The build tools have been moved to the [Build Tools Repository](https://github.com/mozilla/firefox-ios-build-tools). Clone this repo and copy the `scripts` directory into the root of your build repo.

```
% cd ~/Projects
% git clone git@github.com:mozilla/ios-build-tools.git build-tools
% git clone git@github.com:mozilla/firefox-ios.git firefox-ios-23
% cp build-tools/scripts firefox-ios-23
% cd firefox-ios-23
% git checkout -b builds/AuroraV23
% git push --set-upstream origin builds/AuroraV23
% ./checkout.sh
% git status
% vim/emacs Client/Configuration/BaseConfig.xcconfig (Updated Version/Build number as needed)
% git commit Client/Configuration/BaseConfig.xcconfig -m 'Updated build number'
% git add -f Carthage ThirdParty/google-breakpad
% git commit Carthage ThirdParty/google-breakpad -m 'Import dependencies'
```

> **Important** - If you are building for release (App Store), then please update the `INCOMPLETE_LOCALES` array in the the `import-locales.sh` script so that it lists all the incomplete locales to skip for the import. You can check the status on the [L10N dashboard](https://l10n.mozilla-community.org/~flod/webstatus/?product=firefox-ios). Then call `import-locales.sh` with the `--only-complete` flag to automatically remove these incomplete locales after checking out the SVN repository.

> **Important** - If you are building for release (App Store), then please also configure the *Adjust* production environment and production app token in `Client/Configuration/Firefox.xcconfig`

```
% source ~/env/bin/activate
(env)% scripts/import-locales.sh
(env)% git add firefox-ios-l10n Client/*.lproj Extensions/SendTo/*.lproj Extensions/ViewLater/*.lproj Extensions/ShareTo/*.lproj Client.xcodeproj/project.pbxproj
(env)% git commit -m 'Import localized files'
(env)% git push
```

Aurora build:
* Clean build folder
* Archive FennecAurora
* Export for Enterprise Deployment as FennecAurora-23.ipa

App store / TestFlight build:
* Clean build folder
* Archive Firefox
* Export to App Store
