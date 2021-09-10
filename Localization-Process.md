# Overview
The following document gives a step by step guide to how to localize strings. This process might have quirks and lots of warnings. It is a work in progress - both this document and the process itself.

## Requirements
This following are the requirements for running the localization process.
* [firefoxios-l10n](https://github.com/mozilla-l10n/firefoxios-l10n)
* [LocalizationTools](https://github.com/mozilla-mobile/LocalizationTools)
* [Firefox iOS](https://github.com/mozilla-mobile/firefox-ios)
* You'll need to create a fork of the `firefoxios-l10n` repo.

A note on this process. If you run `sh ./bootstrap.sh --importLocales` this will bootstrap the repo and _also_ download the localization tools and repo in the `firefox-ios` folder and you don't have to do it manually.

## Process
Now that you have everything you need, here are the steps you need to take for localization

* Always pull the latest `firefoxios-l10n master` branch. This ensures that you have the latest strings from translators before you do an export and prevents discrepancies when we're exporting.
* Open LocalizationTools project and click `Edit scheme` and select `Run`
* Add arguments to the scheme to configure what you're doing
> * `--project-path <project-path>` Sets the project path. This should point to wherever your `Client.xcodeproj` is
> * `--l10n-project-path <l10n-project-path>` Sets the path of the 
> * `--export/import` Depending on whether you want to run an export/import task
> * `--version` show the version
> * `--help` show help information

* First run `--import` and then run `--export`
* Commit each locale on a separate branch on your fork. You can use this bash script (for now)
```#! /usr/bin/env bash

locale_list=$(find . -mindepth 1 -maxdepth 1 -type d  \( ! -iname ".*" \) | sed 's|^\./||g' | sort)
for locale in ${locale_list};
do
    git add ${locale}/${l10n_file}
    git commit -m "${locale}: Update ${l10n_file}"
done
```

* Push your branch
* Make a PR to the [FireFoxiOS-l10n repo](https://github.com/mozilla-l10n/firefoxios-l10n)
* Once the PR has been approved, merge
* Once we are notified that the strings have been translated, we'll have to do another import on a branch off of `main` in the `firefox-ios` repo
* Make a PR and double check that everything shows up correctly

You have now achieved expert level status on String Localization. Rejoice.
