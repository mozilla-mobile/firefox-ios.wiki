# Overview
This checklist will help you complete both [soft freeze](https://github.com/mozilla-mobile/firefox-ios/issues/8947) and [hard freeze](https://mozilla-hub.atlassian.net/browse/FXIOS-3028) items. The gap between the two is typically three weeks. 

## Prerequisites 
### Access
To be able to perform all tasks from here, you'll need to have permissions for Bitrise, Sentry, and also have a certain level of access to the repo (you should be able to push a branch to the official repo). To get the necessary permissions:
- Bitrise: Talk to your QA lead or your manager. 
- Sentry Cloud: Talk to your QA lead or your manager.
- Provisioning Profile: Bitrise's upload to TestFlight depends on a valid distribution profile. We expect our current provisioning profile to expire around Aug 2023. Make sure this is renewed beforehand!

# Soft Freeze Tasks
### Tickets, Cherry Picks & L10n
A soft freeze means you'll be taking a snapshot of the current `main`, and preparing a release candidate from it. By this point, you're ideally at a place where all tickets of your fix version are in QA verified/Done. There could be times when you have items that are still pending QA, or still in development. 

For any items in development that are marked for your release, you'll need to back port that commit directly into your release candidate. QA will verify it soon after. Builds are preplanned each week to happen on Monday, Wednesday and Saturday. Make sure to mark any tickets you [backport](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-%28Devs%29/_edit#backport) with the proper `fix version` field in the Jira ticket, and mention any particularities QA need to be careful about when testing.

### Soft freeze steps
1. Create version branch with the new release branch name from `main`(i.e. `release/v35` for version 35.0)
2. Create a PR on the `main` branch to bump Bitrise version and info.plist. Note: `main` will be on the current version, so this PR is to get main up to the next version. Here are the steps for that.
    - Update `push_branch` version for the `SPM_Deploy_Prod_Beta` workflow in the trigger_map section (i.e. `v35.0` for version 35.0, and `v35.1` for version 35.1).
    - Update the `BITRISE_RELEASE_VERSION` version in `bitrise.yml` file to match the version you would like to push to TestFlight.
    - If you want the Beta version to be the same as the release version, update the `BITRISE_BETA_VERSION: 'YOUR VERSION NUMBER'` version in `bitrise.yml` file to match the version you would like to push to Beta TestFlight.
    - update version number using `sh update_version.sh firstArgument secondArgument` on the command line. The first argument is the current version and the second argument is the new version (Example: `sh update_version.sh 98.1 99.0`). 
    - TLDR: Example of such a PR [here](https://github.com/mozilla-mobile/firefox-ios/pull/11165/files).
3. Check if update What's New Section needs to be done.
    - Normally, the What’s new section will be automatically updated since it points to the build number that corresponds to BITRISE_RELEASE_VERSION in the Bitrise.yml file. Hence, there is no need to manually update it in info.plist. 
    - If for some reason you don't need a dot version in what's new then remove `dotVersion` from the topic in `AppInfo.swift` in Firefox iOS. Look at [link](https://github.com/mozilla-mobile/firefox-ios/pull/9674) for more details.
    - Here are previous changes regarding release workflow [link 2](https://github.com/mozilla-mobile/firefox-ios/pull/9413/files#diff-a6a5961ec0a54171f2cb10fcbf93458e523758c22f516e1064fcf522aab22245R81-R85)
4. String import through GitHub action, see documentation [here](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process#github-action-import-process). 
5. Notify the team to aim new PRs at the updated fix version by updating the `Current PR Version` topic in the #ios-watercooler channel.

### Optional on Soft freeze day steps
The following tasks don't necessarily have to be done on soft freeze day, but doing them sooner is better.
1. Create a PI request (Product integrity request): 
    - Make sure PI request has due date (can be found in the iOS team calendar)
    - Make sure PI request has soft freeze/hard freeze/release date (can be found in the iOS team calendar)
    - Make sure PI request has regression notes (check with your other teammates and PO as to what QA needs to be careful with this release)
    - Make sure PI request has all tickets listed as to what is needed for this particular release (the tickets that weren't QA yet at least)
    - Make sure PI request has the build number to test
    - [Example ticket](https://mozilla-hub.atlassian.net/browse/QA-1713)
2. Update Security Advisories if needed (see Security Advisories section).
3. String import mid-Beta cycle through GitHub action by pointing to the specific release branch. Follow the iOS calendar to see a schedule when the import needs to happen. See documentation [here](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process#github-action-import-process) on how to do the string import. 

## Security Advisories
See security advisories [page](https://github.com/mozilla-mobile/firefox-ios/wiki/Security-Advisories).

# Hard Freeze Tasks
## Overview
Hard freeze is composed of the following steps. The engineering team is responsible for taking care of point 1, 2, 3 and 9.
1. Fix Release Blockers raised by the QA team
    - [Backport](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-%28Devs%29/_edit#backport) fixes on the release branch, making sure to mark the JIRA ticket with the `fix version` and QA notes in comments.
2. Ensure [string import](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process#github-action-import-process) was completed, and a new build was created. Import needs to be triggered through GitHub actions by pointing to the release branch. This ensures safe import of strings, so no strings that are still used gets removed on that version.
3. Create tag for release in GitHub. See [section](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-(Devs)/#create-tag-for-release-in-github) `Create tag for release in Github`.
4. Release Notes updated in the App Store.
5. Get App Store screenshots and all locales if necessary. 
6. Copy translations from SUMO what's new for a given version, into the Release Description.
7. Submit build to Apple.
8. Release with 7-day rollout.
9. Monitor crash rate through Xcode and Sentry.

### Fix Release Blockers raised by the QA team
As QA regression tests, they'll open GitHub issues. It's good to keep an eye there instead of waiting for issues to be communicated in the PI request. Watch for new issues and ask Product which could be release blockers. After QA is done testing, you'll get a test report email indicating if the build is green/red. If it's red, there will be a list of critical issues that need to be addressed. 

#### Backport
If fixes are required - first merge to main, then use Mergify to uplift the change to the release branch. You need to comment `@Mergifyio backport release/vXXX` on the PR to uplift. Mergify will then open a PR pointing to the release branch for you. Build should be green before merging to release branch. This is what the interaction looks like:

![Screen Shot 2023-01-04 at 4 37 09 PM](https://user-images.githubusercontent.com/11338480/210654661-e53ac523-8c99-4d46-a9ef-0778f7edb58f.png)

### Create tag for release in GitHub
Once the release is ready to go, we need to create the release tag in GitHub. This can be done by navigating to the [release page](https://github.com/mozilla-mobile/firefox-ios/releases) and selecting the `draft a new release` button. 

Release notes should look like [the following](https://github.com/mozilla-mobile/firefox-ios/releases/tag/v107.0).