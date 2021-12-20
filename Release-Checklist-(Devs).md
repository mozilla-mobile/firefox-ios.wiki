# Overview
This checklist will help you complete both [soft freeze](https://github.com/mozilla-mobile/firefox-ios/issues/8947) and [hard freeze](https://mozilla-hub.atlassian.net/browse/FXIOS-3028) items. The gap between the two is typically one week. 

The first half of this document focuses on Soft Freeze tasks. The deliverables from soft freeze are:
- PI request is filed, informing QA team a build will be available very soon (same day)
- A beta build is pushed to TestFlight (via Bitrise). Check for this!

The deliverables from hard freeze are:
- Tagging a release and publishing on Github
- Submitting to Apple for review, ensuring a 7 day rollout. Make sure it's a manual release!

## Prerequisites 
### Access
To be able to perform all tasks from here, you'll need to have permissions for Bitrise, Sentry, and also have a certain level of access to the repo (you should be able to push a branch to the official repo). To get the necessary permissions:
- Bitrise: Talk to your QA lead or your manager. 
- Sentry: Create a ticket on [this board](https://mozilla-hub.atlassian.net/secure/RapidBoard.jspa?rapidView=316&projectKey=SVCSE). 
- Email: (Although not necessarily an access issue) You need to make sure you're added to the right DLs; specifically Firefox-ios-dev@mozilla.com. 
- Provisioning Profile: Bitrise's upload to TestFlight depends on a valid distribution profile. We expect our current provisioning profile to expire around Aug 2022. Make sure this is renewed beforehand!

# Soft Freeze Tasks
### Tickets, Cherry Picks & L10n
A soft freeze means you'll be taking a snapshot of the current `main`, and preparing a release candidate from it. By this point, you're ideally at a place where all tickets of your fix version have been QA verified/closed. However, there could be times where you have items that are still pending QA, or still in development. 
- For any items in dev that are marked for your release, you'll need to cherry pick that commit directly into your release candidate. QA will verify it soon after. 
- For tickets in QA, follow up with your QA team and get a timeline of completion. You can let QA know what items are pending by commenting in the PI request. 

Both the above won't prevent you from completing the soft freeze checklist. Just make sure to cherry pick the necessary commits and follow up on when a new beta becomes available. Typically, with each cherry pick onto the release candidate, a new build will be pushed to TestFlight by Bitrise. 


## Bitrise
Do the following in `main`, then cherry pick that commit into the version branch. 
- Add trigger for release branch to run workflow 'Deploy_Prod_Beta' in bitrise.yml. This can be done in Bitrise, but is best done directly in the bitrise.yml file. In `bitrise.yml`:
    - Search for `push_branch: v`. You should be in the `trigger_map` section.
    - Make sure you're editing the `Deploy_Prod_Beta` workflow
    - Update the branch name to the new release branch name (ie. `v35.x` for version 35.0)
    - Update the `BITRISE_RELEASE_VERSION: 'YOUR VERSION NUMBER'` version in `bitrise.yml` file to match the version you would like to push to testflight
    - If you want the Beta version to be the same as the release version, update the `BITRISE_BETA_VERSION: 'YOUR VERSION NUMBER'` version in `bitrise.yml` file to match the version you would like to push to Beta testflight

## Git and source changes
On the day of Soft Freeze, create a new branch based on the most up to date `main`.
- Create new vXX.x branch/update existing branch.
    - The branch naming convention for release candidates is `v37.0.1`, if you are pushing a v37.0.1 release. 
- Update version number using `sh update_version.sh XX.x` on the command line
- Update Whats New Section

    - What’s new section has been updated and it points to the build number that corresponds to BITRISE_RELEASE_VERSION in the Bitrise.yml file hence there is no need to manually update it in info.plist. 
    - If for some reason you don't need a dot version in whats new then remove `dotVersion` from the topic in `AppInfo.swift` in Firefox iOS

 // By default we don't want to add dot version to what's new section. Set this to true if you'd like to add dot version for whats new article in AppInfo.swift.

`let shouldAddDotVersion = false`

- Look at ([link 1](https://github.com/mozilla-mobile/firefox-ios/pull/9674)) and ([link 2](https://github.com/mozilla-mobile/firefox-ios/pull/9413/files#diff-a6a5961ec0a54171f2cb10fcbf93458e523758c22f516e1064fcf522aab22245R81-R85)) for more information related to whats new changes.


Push the branch to the official repo. 

## Sentry
- Create new project in [Sentry](https://sentry-fm.prod.mozaws.net/mozilla/) named `firefox-ios-xxx`. (For v20.0, you would create `firefox-ios-200`, for example.)
- Grab the private DSN URL from that product (found in your newly created project > Settings > Client Keys), and use it to update BitRise secrets for SENTRY_DSN (found in the Workflow tab under Secrets)

## Jira PI Request
[Example ticket](https://jira.mozilla.com/browse/PI-540)

## Security Advisories
### Access
To be able to do this, you'll need access to the repositories. As of 2021/07, message @dveditz or @tritter on Slack to ask for access. You'll need to be part of either Mozilla or Mozilla-mobile GitHub org, and have your GitHub identity verified on [PeopleMo](https://people.mozilla.org/)
### Setup
- git clone https://github.com/mozilla/foundation-security-advisories-private.git
- git clone https://github.com/tomrittervg/secadv.git
- cd secadv && cp apikey-example.py apikey.py
- Go to https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey and create an API key. Paste it in apikey.py
### Checking for Advisories
_Make sure that the security bugs have an updated tracking flag with the correct version number_
- cd ../secadv
- ./ios_advisories (version)
-- (I needed to do `/Users/garv/Library/Python/2.7/bin/pip install requests` first)

#### missing advisory.txt
- create this file following https://wiki.mozilla.org/Security/Firefox/Security_Bug_Life_Cycle/Security_Advisories#Write_the_advisories
- attach it to the bug
- ask in #release-coordination for a CVE number `@dveditz @tritter I need a CVE for https://bugzilla.mozilla.org/show_bug.cgi?id=xxx`

### Generate Advisory
- `cd foundation-security-advisories-private` 
- `pip install -r requirements.txt`
-- (`/Users/garv/Library/Python/2.7/bin/pip` in my case)

#### Generate the new advisory:
- `ls announce/2020`  (and note the last file present there)
- `cd ../secadv`
- `./ios_advisories (version) > ../foundation-security-advisories-private/announce/2020/mfsa2020-<xx>.yml`
Hopefully there are no errors. If it has errors and you need help, contact [sec-team].

##### Double check the file:
- `less ../foundation-security-advisories-private/announce/2020/mfsa2020-<xx>.yml`
- update the date in the file (labelled with 'FIXME'), or else check_advisories.py will fail
- Confirm it makes sense and adheres to the norms (https://wiki.mozilla.org/Security/Firefox/Security_Bug_Life_Cycle/Security_Advisories#Review_it_yourself)
- `cd ../foundation-security-advisories-private`
- `./check_advisories.py --all`
##### Add and commit the file:
- `git add announce/2020/mfsa-<xx>.yml`
- `git commit -m “Advisories for iOS Release Foo”`
- `git push origin`
##### Await Apple approval of App

### Publish Advisory
When Apple has approved the app, and you are ready to release it to users, go to #release-coordination on Slack
Link to your specific commit in foundation-security-advisories-private and ask for the advisory to be made public. 
Tag @tritter @dveditz for visibility

# Hard Freeze Tasks
## QA & Release Blockers
As QA regression tests, they'll be opening Github issues. It's good to keep an eye there instead of waiting for issues to be communicated in the PI request. Watch for new issues and ask Product which could be release blockers. 

After all's completed, you'll get a test report email indicating if the build is green/red. If it's red, there will be a list of critical issues that need to be addressed. 

If fixes are required - first merge to main, then cherry pick into the release candidate and follow it through from Bitrise to TestFlight. Communicate to QA that another build is ready in the PI request. 

## App Store Connect
- Ensure release is set to use a 7-day rollout
- Copy translations from SUMO what's new for a given version, into the Release Description.
