# [Manual String import process](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#manual-string-import-process)

> ⚠️ Shouldn't be done anymore, use [Github actions](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/) instead to import and export. This documentation is here for now in case it would be needed to debug the string import/export process. ⚠️

## [Requirements for manual string import](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#requirements-for-manual-string-import)

This following repos are the required to run the localization process.

- [firefoxios-l10n](https://github.com/mozilla-l10n/firefoxios-l10n) - [Github Link](https://github.com/mozilla-l10n/firefoxios-l10n.git) - you'll need both the repo as well as your own fork of this repo
- [LocalizationTools](https://github.com/mozilla-mobile/LocalizationTools) - [Github Link](https://github.com/mozilla-mobile/LocalizationTools.git)
- [Firefox iOS](https://github.com/mozilla-mobile/firefox-ios) - [Github Link](https://github.com/mozilla-mobile/firefox-ios.git)

A note on this process. If you run sh ./bootstrap.sh --importLocales this will bootstrap the main Firefox-iOS repo and also download the localization tools and l10n repo in the firefox-ios folder and you don't have to do it manually.

You can also do this manually, of course. Either way, note the location of the l10n repo as you will need it later.

## [Manual Setup](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#manual-setup)

Now that you have everything you need, here are the steps you need to take for localization.

- When you begin the process always pull the latest firefoxios-l10n master branch. This ensures that you have the latest strings from translators before you do an export and prevents discrepancies when we're exporting.
- Open the LocalizationTools project. If you have an error, you might need to adjust the swift-tools-version, located in Package.swift. Either upgrade or downgrade it depending on your swift-tools-version. As of Sep 2021, 5.4 will work fine.
- Now, click Edit scheme and select the Run scheme.
- Add arguments to the scheme to configure what you're doing

>        --project-path "project-path" Sets the project path to firefox-ios. This should point to wherever your Client.xcodeproj is, and specify the project file in the path as well. You should write the full path to the Client.xcodeproj, which can be found using pwd command in a terminal.
>        --l10n-project-path "l10n-project-path" Sets the path to the firefoxios-l10n repo. You should write the full path to the firefoxios-l10n repo, which can be found using pwd command in a terminal.
>        --export/import Depending on whether you want to run an export/import task
>        --version show the version
>        --help show help information

## [Manual Imports](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#manual-imports)

> ⚠️ Shouldn't be done anymore, use Github actions instead to import. This documentation is here for now in case it would be needed to debug the string import/export process. ⚠️
> Note: Even if your goal is to export, you still need to import first. This ensures that string translation fixes for existing strings are present during the export.

After setting the arguments above, let it run with the --import argument. Importing will take a while. Be aware that you'll see lots of errors & warnings in the console. You can ignore these - it won't affect your import process.

After the process is complete, you'll see a list of files modified in your firefox-ios repo. If your goal was to import newly available/translated strings, you can commit the necessary files and create a PR on firefox-ios.

### [Import runs, but there are no changes on the firefox-ios repo](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#import-runs-but-there-are-no-changes-on-the-firefox-ios-repo)

One reason this may be happening is because of how Xcode is named on your system. If you have multiple versions of Xcode, you may have named them `Xcode 13.0`, `Xcode 12.4` etc. In the logs, look for:

> Command line invocation:
>     /Applications/Xcode 13.0.app/Contents/Developer/usr/bin/xcodebuild -importLocalizations -project ...

The Xcode part of the command line invocation, in this example, should be /Applications/Xcode\ 13.0.app/... but it seems that it doesn't get called correctly. You must rename your Xcode, in this situation, to not have a space - Xcode13.0 in this example. This should fix the problem and allow you to import successfully.

## [Manual Exports](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#manual-exports)

> ⚠️ Shouldn't be done anymore, use Github actions instead to export. This documentation is here for now in case it would be needed to debug the string import/export process. ⚠️
> Note: Imports need to happen before you do an export! Follow the process above and come back here after.

- Be sure that new string comments are understandable to localizers. Make sure comments are descriptive and don't rely on knowing the context of the new string.
- Here, we'll switch to the `--export` argument
    - Importing will result in changes in `firefox-ios`. Exporting will result in changes in firefoxios-l10n.
- Each locale modification will need a separate commit. You can use this bash script (for now)

```
#! /usr/bin/env bash

l10n_file="firefox-ios.xliff"
locale_list=$(find . -mindepth 1 -maxdepth 1 -type d  \( ! -iname ".*" \) | sed 's|^\./||g' | sort)
for locale in ${locale_list};
do
    git add ${locale}/${l10n_file}     git commit -m "${locale}: Update ${l10n_file}"
done
```

- Push your branch to your fork
- Make a PR to [firefoxios-l10n repo](https://github.com/mozilla-l10n/firefoxios-l10n) master
- Once the PR has been approved, merge
- Once we are notified that the strings have been translated, we'll have to do another import on a branch off of main in the firefox-ios repo
- Make a PR and double check that everything shows up correctly

You have now achieved expert level status on String Localization. Rejoice. Celebrate! Do a victory dance!!!

---

## A note on `InfoPlist.strings`

- Info.plist strings translations are inside the localized `InfoPlist.strings` files. 
  - The automated process should also collect these. You can check by inspecting the outputs of the "Firefox: Reference String Linter" check on your PR, then inspecting the generated `firefox-ios.xliff` file.
- The strings you see in the `Info.plist` file are *not* what get used when you run the app. The localized strings are used. 
  - To check: test changing `NSCameraUsageDescription` in `Info.plist`--the camera permission will not change in the app, but will continue to show the localized text from the matching `InfoPlist.strings` files
- When adding/updating a string, update the `en-US.lproj/InfoPlist.strings` file (it's the file named `InfoPlist` under which all other files are nested in the Xcode folder hierarchy). For good measure you can update the `en.lproj` one as well (the top of the sublist, labelled `InfoPlist (English)`).
  - It seems Xcode or the l10n process may automate at least *some* of this for standard strings, because it seems strings like `NSSpeechRecognitionUsageDescription` exist only in the Info.plist file but were still translated in the InfoPlist.strings subfiles
- Add a comment to new strings in the `InfoPlist` file to give translators the necessary context.
<img width="399" height="212" alt="Screenshot 2026-06-16 at 2 04 54 PM" src="https://github.com/user-attachments/assets/e78a25be-da75-4bc4-a1e4-ad8986c24506" />

### Examples
- Adding a new "App Icon" string to the Info.plist `UIApplicationShortcutItems`s:
  - [PR adding the string](https://github.com/mozilla-mobile/firefox-ios/pull/34089/changes)
  - [PR to the l10n repo extracting this and new strings](https://github.com/mozilla-l10n/firefoxios-l10n/pull/333/changes)
  - [Translations coming in on Pontoon](https://pontoon.mozilla.org/entities/335261/) for this new key


