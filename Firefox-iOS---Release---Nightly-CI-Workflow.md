This document is meant as an information guide for delivering Firefox iOS nightly betas and release workflow.

## Nightly Flow

In order to deliver a build every night we’ll leverage our `main` branch with a scheduled Bitrise setup that will send builds everyday at 11PM and use `Deploy_Beta` workflow to push out a build from `main` branch. 

### Note: 
- Since builds are triggered from `main`, the Nightly flow is not affected by how we keep our release branches i.e. tag them or make a new branch from main.

- What’s new section has been updated and it points to the build number that corresponds to BITRISE_NIGHTLY_VERSION in the Bitrise.yml file hence there is no need to manually update it in info.plist ([link](https://github.com/mozilla-mobile/firefox-ios/pull/9413/files#diff-a6a5961ec0a54171f2cb10fcbf93458e523758c22f516e1064fcf522aab22245R81-R85)).

- We have set a higher version 9000 for nightly in the Bitrise environment variable BITRISE_NIGHTLY_VERSION. We did this because iOS beta approval for a new version takes time and approval for a higher version will only happens once and anyone can consume it who is part of our Nightly channel in Appstore Connect Group.

- Sentry has a specific area for Nightly builds in the link below and we check the version number 9000 and whether the build is of type Beta in Firefox iOs before assigning this sentry sentry DSN. In the Bitrise secrets tab we have SENTRY_NIGHTLY_DSN that contains the correct value for nightly builds which we consume in Firefox iOS ([link](https://github.com/mozilla-mobile/firefox-ios/pull/9413/commits/88eb9ee2186ea2af1f956285f319b37ed761b6b9#diff-66b101608793786a055c993e77e039544877ea9880f2491e5219ba3d90f3fa17R105-R106)).
https://sentry-fm.prod.mozaws.net/mozilla/firefox-ios-nightly-9000/ 

<img width="738" alt="image" src="https://user-images.githubusercontent.com/8919439/139926510-1afc1a85-f5e4-4ac7-8156-76d9add1b789.png">

## Release Flow

Release workflow is very similar to how Nightly works except there are minor changes. 
Release branches are cut from `main` when we enter soft code freeze mode.

**Uplift Flow**: Folks will cherry-pick their own commits and get confirmation from the Product Manager (Daniela) before adding a particular commit past Soft / Hard code freeze 


### Steps:
- Make a release branch (release/vXX.x) 

- Update the release version number in the release branch and main using `sh update_version.sh XX.x YY.y` command where XX.x is older version and YY.y is newer version. This will update both plist and Bitrise.yml

- Update `BITRISE_RELEASE_VERSION` in the `Bitrise.yml` file ([link](https://github.com/mozilla-mobile/firefox-ios/pull/9413/files#diff-61d1ee831cb1df242161a7d23171914a1d5d628c7659b52db957d80a9394bd68R1144)) to match the release version along with the trigger_map to match the corresponding release branch

- We no longer need to update what’s new section in info plist as that is now automatically fetched from the version number ([link](https://github.com/mozilla-mobile/firefox-ios/pull/9413/files#diff-a6a5961ec0a54171f2cb10fcbf93458e523758c22f516e1064fcf522aab22245R81-R85)).

- **Note**: For github releases, after a successful release make sure to tag the `release/vXX.x` branch as `vXX.x` in github releases
<img width="1075" alt="Screen Shot 2021-11-02 at 2 49 01 PM" src="https://user-images.githubusercontent.com/8919439/139926686-d6262b76-b9d1-43fb-96dd-767b471160e5.png">