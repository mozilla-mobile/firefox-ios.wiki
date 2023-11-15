# Overview
> For documentation on how to add strings in the repo, please look into [this wiki page](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings).

The following document gives a step by step guide for the string localization process, meaning the import and the export of strings and their translations in our project. 

## Github action import process
The string import refers to the import of strings from the l10n repository to the Firefox for iOS repository. The string export refers to the reverse action, which is to export strings from the Firefox for iOS repository to the l10n repository. Both of those actions are handled by Github actions. The import action lives in Firefox for iOS, while the export action lives in the l10n repository. The Firefox for iOS team is responsible for reviewing the import PRs opened towards main and releases, and ensuring the strings added in the repo are following the l10n rules. See [documentation](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings) on how to add strings for this.

### Import
String import from the [firefoxios-l10n](https://github.com/mozilla-l10n/firefoxios-l10n) repository happens once a week and points to the `main` branch. The Github action opens a PR, which then needs to be reviewed and merged by the developer team. Importing strings can also be done by pointing to a certain branch. For example, on hard freeze a string import can be triggered by running the [`Create a PR with changes after importing strings`](https://github.com/mozilla-mobile/firefox-ios/actions/workflows/import-strings.yml) workflow, and writing down the targeted version of the branch as shown in following picture:

<img width="374" alt="Screen Shot 2022-09-12 at 1 36 19 PM" src="https://user-images.githubusercontent.com/11338480/189719891-0e4d0cbd-55b7-49b2-b255-2e067b42dbf1.png">

### Export
String export happens by adding new strings into the Firefox for iOS [strings file](https://github.com/mozilla-mobile/firefox-ios/blob/main/Client/Frontend/Strings.swift). Any developer adding new strings to the project should be familiar with the principles described in [l10n documentation](https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html#make-strings-properly-localizable). 

See [documentation](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings) on how to add strings for the detailed steps.

## [Manual String import and export process](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#manual-string-import-process)

> ⚠️ Shouldn't be done anymore, use Github actions instead to import and export. This documentation located [here](https://github.com/mozilla-mobile/firefox-ios/wiki/Manual-string-import-and-export-process) is in case it would be needed to debug the string import/export process only. ⚠️