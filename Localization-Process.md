# Overview
> For documentation on how to add strings in the repo, please look into [this wiki page](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings).

The following document gives a step by step guide for the string localization process, meaning the import and the export of strings and their translations in our project. We also added a section to provide more clarity for our strings freeze process.

## Github action import process
The string import refers to the import of strings from the l10n repository to the Firefox for iOS repository. The string export refers to the reverse action, which is to export strings from the Firefox for iOS repository to the l10n repository. Both of those actions are handled by Github actions. The import action lives in Firefox for iOS, while the export action lives in the l10n repository. The Firefox for iOS team is responsible for reviewing the import PRs opened towards main and releases, and ensuring the strings added in the repo are following the l10n rules. See [documentation](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings) on how to add strings for this.

### Import
String import from the [firefoxios-l10n](https://github.com/mozilla-l10n/firefoxios-l10n) repository happens once a week and points to the `main` branch. The Github action opens a PR, which then needs to be reviewed and merged by the developer team. Importing strings can also be done by pointing to a certain branch. For example, on hard freeze a string import can be triggered by running the [`Create a PR with changes after importing strings`](https://github.com/mozilla-mobile/firefox-ios/actions/workflows/import-strings.yml) workflow, and writing down the targeted version of the branch as shown in following picture:

<img width="374" alt="Screen Shot 2022-09-12 at 1 36 19 PM" src="https://user-images.githubusercontent.com/11338480/189719891-0e4d0cbd-55b7-49b2-b255-2e067b42dbf1.png">

### Export
String export happens by adding new strings into the Firefox for iOS [strings file](https://github.com/mozilla-mobile/firefox-ios/blob/main/Client/Frontend/Strings.swift). Any developer adding new strings to the project should be familiar with the principles described in [l10n documentation](https://mozilla-l10n.github.io/documentation/localization/dev_best_practices.html#make-strings-properly-localizable). 

See [documentation](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings) on how to add strings for the detailed steps.

## Strings Freeze Process
On the team, we have a string freeze day for each release. This string freeze occurs about a week prior to the Soft Code Freeze, which can be confirmed by checking the team's calendar. We do an early string freeze to allow time for volunteers to provide translations for our strings prior to our release. More about soft freeze and hard freeze workflow is discussed in the [release checklist](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist).

There will be a string freeze ticket that will get assigned to a developer on the team that will be in charge of this process for the release. A week before the string freeze day, the developer assigned to the ticket should remind all iOS developers about the upcoming deadline. 

To ensure a smooth and efficient process during this critical phase, please kindly announce to the team about the upcoming string freeze day and include the following in the ios dev channel:
* Version Information: The current string freeze applies to [Specify the version number]. Please make sure to check your work against this version before the deadline.
* Pull Requests for Strings: If you have string-related changes to submit, please remember to create separate pull requests specifically for these tickets and follow the guidelines in this [wiki](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings) to add, modify or remove strings.

After strings are all in for the release (approx. 1 - 2 days after the announcement), message the Mobile Localization Program Manager. The program manager will run a script, that will extract the strings and upload them for translation. If there are any issues, the program manager may come back to you requesting changes such as to update one of the new strings or to add a version upgrade to an old string. You will need to communicate this back to the respective engineers, who updated the strings, and they will need to create a new PR to address the changes requested.

Once changes are made, confirm with the program manager that strings look good for the release and this process should be completed prior to the string freeze deadline.

## [Manual String import and export process](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process/4d99c68f7869caef16dc80cca230b9a0aae9079c#manual-string-import-process)

> ⚠️ Shouldn't be done anymore, use Github actions instead to import and export. This documentation located [here](https://github.com/mozilla-mobile/firefox-ios/wiki/Manual-string-import-and-export-process) is in case it would be needed to debug the string import/export process only. ⚠️