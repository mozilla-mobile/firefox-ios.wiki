# Overview
This checklist will help you complete both [soft freeze](https://github.com/mozilla-mobile/firefox-ios/issues/8947) and [hard freeze](https://mozilla-hub.atlassian.net/browse/FXIOS-3028) items. The gap between the two is typically one week. 

The first half of this document focuses on Soft Freeze tasks. The deliverables from soft freeze are:
- PI request is filed, informing QA team a build will be available very soon (same day)
    - Specific information needs to be included in the PI request, please see [PI request detail section](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-(Devs)#optional-on-soft-freeze-day-steps) for more information on this.
- A beta build is pushed to TestFlight (via Bitrise). Check for this!

The deliverables from hard freeze are:
- Tagging a release and publishing on Github
- Submitting to Apple for review, ensuring a 7 day rollout. Make sure it's a manual release!

## Prerequisites 
### Access
To be able to perform all tasks from here, you'll need to have permissions for Bitrise, Sentry, and also have a certain level of access to the repo (you should be able to push a branch to the official repo). To get the necessary permissions:
- Bitrise: Talk to your QA lead or your manager. 
- Sentry Cloud: Talk to your QA lead or your manager.
- Email: (Although not necessarily an access issue) You need to make sure you're added to the right DLs; specifically Firefox-ios-dev@mozilla.com. 
- Provisioning Profile: Bitrise's upload to TestFlight depends on a valid distribution profile. We expect our current provisioning profile to expire around Aug 2022. Make sure this is renewed beforehand!

# Soft Freeze Tasks
### Tickets, Cherry Picks & L10n
A soft freeze means you'll be taking a snapshot of the current `main`, and preparing a release candidate from it. By this point, you're ideally at a place where all tickets of your fix version have been QA verified/closed. However, there could be times where you have items that are still pending QA, or still in development. 
- For any items in dev that are marked for your release, you'll need to cherry pick that commit directly into your release candidate. QA will verify it soon after. 
- For tickets in QA, follow up with your QA team and get a timeline of completion. You can let QA know what items are pending by commenting in the PI request. Please see [PI request detail section](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-(Devs)#optional-on-soft-freeze-day-steps) for more information about this.

Both the above won't prevent you from completing the soft freeze checklist. Just make sure to cherry pick the necessary commits and follow up on when a new beta becomes available. Typically, with each cherry pick onto the release candidate, a new build will be pushed to TestFlight by Bitrise. 

### Soft freeze steps
1. Create version branch with the new release branch name (ie. `v35.0` for version 35.0, and `v35.1` for version 35.1)
2. Create a PR on the `main` branch to bump Bitrise version and info.plist:
    - Update `push_branch` version for the `SPM_Deploy_Prod_Beta` workflow in the trigger_map section (ie. `v35.0` for version 35.0, and `v35.1` for version 35.1).
    - Update the `BITRISE_RELEASE_VERSION` version in `bitrise.yml` file to match the version you would like to push to testflight.
    - If you want the Beta version to be the same as the release version, update the `BITRISE_BETA_VERSION: 'YOUR VERSION NUMBER'` version in `bitrise.yml` file to match the version you would like to push to Beta testflight.
    - update version number using `sh update_version.sh firstArgument secondArgument` on the command line. The first argument is the current version and the second argument is the new version (Example: `sh update_version.sh 98.1 99.0`). 
    - TLDR: Example of such a PR [here](https://github.com/mozilla-mobile/firefox-ios/pull/11165/files).
3. Cherry pick bump version PR once merged in `main` onto the new release branch.
4. Check if update Whats New Section needs to be done.
    - Normally, the What’s new section will be automatically updated since it points to the build number that corresponds to BITRISE_RELEASE_VERSION in the Bitrise.yml file. Hence there is no need to manually update it in info.plist. 
    - If for some reason you don't need a dot version in whats new then remove `dotVersion` from the topic in `AppInfo.swift` in Firefox iOS. Look at [link](https://github.com/mozilla-mobile/firefox-ios/pull/9674) for more details.
    - Here are previous changes regarding release workflow [link 2](https://github.com/mozilla-mobile/firefox-ios/pull/9413/files#diff-a6a5961ec0a54171f2cb10fcbf93458e523758c22f516e1064fcf522aab22245R81-R85)
5. Push version branch to Mozilla's remote.

### Optional on Soft freeze day steps
The following tasks don't necessarily have to be done on soft freeze day, but needs to happen before hard freeze day.
1. Ensure [string import](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process#process-overview) was completed for L10N (if needed). Now we have github actions that automatically do the import for us so normally there is nothing here to do. [Example PR](https://github.com/mozilla-mobile/firefox-ios/pull/11036).
2. Create a PI request (Product integrity request): 
    - Make sure PI request has due date (can be found in the iOS team calendar)
    - Make sure PI request has soft freeze/hard freeze/release date (can be found in the iOS team calendar)
    - Make sure PI request has regression notes (check with your other teammates and PO as to what QA needs to be careful for this release)
    - Make sure PI request has all tickets listed as to what is needed for this particular release (the tickets that weren't QA yet at least)
    - Make sure PI request has the build number to test
    - [Example ticket](https://mozilla-hub.atlassian.net/browse/QA-1439)
3. Update Security Advisories if needed (see Security Advisories section).
4. Send beta build to external beta testers.

## Security Advisories
This section documents the process to create security advisories for Firefox for iOS. If you're looking for what the advisories actually are; please go to this [webpage](https://www.mozilla.org/en-US/security/advisories/).

The general process, omitting getting access and first time setup is to:
- Check for advisories for current release version. This is where we make sure the bugzilla ticket has the required information and tagged properly.
- Generate advisories to be sent on the security advisories repository. 
- Publish advisories once the release was done.

### Access and roles
To be able to do a security advisories, you'll need specific accesses and roles. 
- You'll need to be part of either Mozilla or Mozilla-mobile GitHub org. You can check if you are part of a group directly on your Github Profile.
- Add your GitHub identity verified on [PeopleMo](https://people.mozilla.org/). You can add your GitHub identity directly on your PeopleMo profile page.
- As of 2022/03, message @tritter on Slack to ask for access to https://github.com/mozilla/foundation-security-advisories-private.git

### Setup
- git clone https://github.com/mozilla/foundation-security-advisories-private.git
- git clone https://github.com/tomrittervg/secadv.git
- cd secadv && cp apikey-example.py apikey.py
- Go to https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey and create an API key. Paste it in apikey.py by keeping the leading and trailing ".

#### Python virtual environment
Running security advisories script requires a python script. This is done easily by installing requirements in a virtual environment. There's more than one way to do this, but here's one:
- Install virtual environment with `pip3 install virtualenv`
- Navigate to the root of the secadv project
- Create virtual environment with `virtualenv -p python3 secadv-env`
- Activate the virtual environment with `source secadv-env/bin/activate`
- Install project requirements with `pip install requests`
- Each time you wanna run the security advisories you'll have to activate the virtual environment first

### Checking for Advisories
- Make sure that the security bugs have an updated tracking flag with the correct version number. If the flag doesn't exists for the particular version, you can check in with the #release-coordination people. If you have admin access you can do the change on the [admin page](https://bugzilla.mozilla.org/page.cgi?id=tracking_flags_admin_list.html).
- Navigate to the root of the secadv project
- Activate your virtual environment with `source secadv-env/bin/activate`
- Run the python script `./ios_advisories.py [version]` 
    - Example for v99.0 `./ios_advisories.py 99`
    - Example for v99.1 `./ios_advisories.py 99.1`

#### Missing advisory.txt
- Create this file following the [documentation](https://wiki.mozilla.org/Security/Firefox/Security_Bug_Life_Cycle/Security_Advisories#Write_the_advisories)
- Attach it to the bug
- Ask in #release-coordination for a CVE (Common Vulnerabilities and Exposures) number `@dveditz @tritter I need a CVE for https://bugzilla.mozilla.org/show_bug.cgi?id=xxx`

### Generate Advisory
- Navigate to the root of the foundation-security-advisories-private project
- Create virtual environment for this repository as it was done for secadv project
- Install project requirements with `pip install -r requirements.txt`

#### Generate the new advisory:
- Find the latest .yml file present in the announcement folder `ls announce/2022`
- Navigate to the root of the secadv project and activate the virtual environment
- Run the security advisories script with the following command: `./ios_advisories.py [version] > ../foundation-security-advisories-private/announce/2022/mfsa2022-<xx>.yml`. This will output the python results inside the yml file.

Hopefully there are no errors. If it has errors and you need help, contact the [sec-team].

##### Double check the file:
- `less ../foundation-security-advisories-private/announce/2022/mfsa2022-<xx>.yml`
- Update the date in the file (labeled with 'FIXME'), or else check_advisories.py will fail. This date needs to be the date of the release.  If you don't have the date you can put a placeholder until you have it. When you have the final date you can commit it.
- Confirm it makes sense and adheres to the norms (https://wiki.mozilla.org/Security/Firefox/Security_Bug_Life_Cycle/Security_Advisories#Review_it_yourself)
- `cd ../foundation-security-advisories-private`
- `./check_advisories.py --all`

##### Add and commit the file:
- `git add announce/2022/mfsa-<xx>.yml`
- `git commit -m “Advisories for iOS Release Foo”`
- `git push origin`

##### Await Apple approval of App
Once the release has been made, the next step can be done which is to publish the advisories.

### Publish Advisory
When Apple has approved the app, and you are ready to release it to users, go to #release-coordination on Slack
Link to your specific commit in foundation-security-advisories-private and ask for the advisory to be made public. 
Tag @tritter @dveditz for visibility

# Hard Freeze Tasks
## Overview
Hard freeze is composed of the following steps. The engineering team is responsible of taking care of point 1 and 2.
1. Fix Release Blockers raised by the QA team
    - Uplift fixes on the release branch
    - Update PI request to inform QA of new build. Include the bugfixes tasks and build number in the PI request.
2. Create tag for release in Github. See [section](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-(Devs)/#create-tag-for-release-in-github) `Create tag for release in Github`.
3. Release Notes updated in the App Store
4. Get App Store screenshots and all locales if necessary. 
5. Copy translations from SUMO what's new for a given version, into the Release Description.
6. Submit build to Apple
7. Release with 7-day rollout

### Fix Release Blockers raised by the QA team
As QA regression tests, they'll open Github issues. It's good to keep an eye there instead of waiting for issues to be communicated in the PI request. Watch for new issues and ask Product which could be release blockers. 

After QA is done testing, you'll get a test report email indicating if the build is green/red. If it's red, there will be a list of critical issues that need to be addressed. 

If fixes are required - first merge to main, then cherry pick into the release candidate and follow it through from Bitrise to TestFlight. Communicate to QA that another build is ready in the PI request. Include the bugfixes tasks and build number in the PI request. Do this until QA states that the build is green and ready to go.

### Create tag for release in Github
Once the release is ready to go, we need to create a the release tag in Github. This can be done by navigating to the [release page](https://github.com/mozilla-mobile/firefox-ios/releases) and selecting the `draft a new release` button. We then specify the following:
- Branch of the release
- Build number
- Difference with previous release version. For version 98.0 to 99.0 the comparison link should be the following `https://github.com/mozilla-mobile/firefox-ios/compare/v98.0...v99.0`
- List of who contributed to enable this release
    - This list is currently build manually. We tag external contributors and which commit they have contributed. 
    - Following command can be used to help build this list: `git shortlog olderVersionHash..newestVersionHash -e > contributors.txt`
- Assets section will be generated automatically when the release is published 

Here is an [example](https://github.com/mozilla-mobile/firefox-ios/releases/tag/v97.0) and another [example](https://github.com/mozilla-mobile/firefox-ios/releases/tag/v98.1) for a dot release.