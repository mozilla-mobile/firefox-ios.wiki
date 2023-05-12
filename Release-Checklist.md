# Overview
These are instructions for preparing a release branch for Firefox iOS and starting the next Nightly development cycle. This will cover which steps release management covers, and which steps developers should cover. Note that the gap between the soft freeze and hard freeze is typically three weeks.

# Soft Freeze Tasks
## [Release management] Creating a new Beta release branch
> This part is 100% covered by the Release Management team. The dev team should not perform these steps.

We'll be taking a snapshot of the current `main`, and preparing a release candidate from it. See [Firefox Release Calendar](https://wiki.mozilla.org/Release_Management/Calendar).
1. Branch from main to `release/vXXX`
2. Bump the version to `XXX.0` by running the script `update_version.sh` in `main` branch
3. Edit the branch in the Firefox-iOS `SPM_Deploy_Prod_Beta` scheduled Bitrise build to `release/vXXX`
4. Trigger the Firefox-iOS `SPM_Deploy_Prod_Beta` Bitrise build workflow for the `release/vXXX` branch
5. Verify the Bitrise build for Firefox-iOS passed, and the app was pushed to TestFlight
6. Add the Internal Group to the TestFlight build to start the iOS review 
7. Trigger the string import GitHub action. Normally triggered on Soft freeze day and Hard freeze day. See documentation [here](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process#github-action-import-process). 
8. Create a PI request in Jira for Firefox-iOS `vXXX`
9. Post in `#firefox-ios-releases` channel the PI request link, so devs has access to update it

## [Dev team] Handle release Branch support tasks
1. Once release management has created the release branch, notify the team to aim new PRs at the updated fix version by updating the `Current PR Version` topic in the #ios-watercooler channel.
2. Back ports bug fixes commits towards the release branch. Make sure to mark any tickets you [back port](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist/_edit#back-port) with the proper `fix version` field in the Jira ticket, and mention any particularities QA need to be careful about when testing. 
3. Update the PI request. Release management won't update the PI request with comments on what was back ported, so make sure you update the PI request with the latest information as well. Note that builds are preplanned each week to happen on Tuesday, Thursday and Sunday.
4. Update Security Advisories if needed (see Security Advisories [page](https://github.com/mozilla-mobile/firefox-ios/wiki/Security-Advisories).

### Notes for Hotfixes/Dot releases/Rapid releases
For hotfixes, dot releases or rapid releases release management can handle the PI request updates since the number of back ports are normally low. 

# Hard Freeze Tasks
## [Release management] Preparing hard freeze
> This part is 100% covered by the Release Management team. The dev team should not perform these steps.
1. Check if there are any missing back ports from the previous release
2. Check if there are any pending PRs
3. Sync with the iOS team for Hard Freeze
4. Run the strings import GitHub action
5. Update PI request if there's been any changes since the last QA sign off
6. Verify that Firefox iOS release is available in TestFlight
7. Monitor for QA manual testing sign off for Firefox iOS
8. Add the External Beta Testers group to the TestFlight Build
9. Gather release notes
10. Submit Firefox iOS in the App Store for review

## [Dev team] Supporting the release tasks
1. Fix Release Blockers raised by the QA team. As QA regression tests, they'll open GitHub issues. Watch for new issues and ask Product which could be release blockers. After QA is done testing, you'll get a test report email indicating if the build is green/red. If it's red, there will be a list of critical issues that need to be addressed and back ported. See section about [back ports](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist/_edit#back-port) for more information.
2. Monitor crash rate through Xcode and Sentry.

### Back port
Make sure to mark any tickets you back port with the proper `fix version` field in the Jira ticket, and mention any particularities QA need to be careful about when testing. Release management won't update the PI request with comments on what was back ported, so make sure you update the PI request with the latest information as well. Builds are preplanned each week to happen on Tuesday, Thursday and Sunday.

If fixes are required - first merge to main, then use Mergify to uplift the change to the release branch. You need to comment `@Mergifyio backport release/vXXX` on the PR to uplift. Mergify will then open a PR pointing to the release branch for you. Build should be green before merging to release branch.

## [Release management] Go Live day
> This part is 100% covered by the Release Management team. The dev team should not perform these steps.
1. Publish Firefox iOS to the App Store 
2. Tag the Firefox iOS release in GitHub
3. Bump the Firefox iOS version in the release branch to `XXX.1`