## In BuddyBuild, for an ITC build:
- Set schemes to Firefox / Firefox Beta
- enable: build for archive
- disable: only run tests
- optional: disable tests
- In `Deployments` tab, deploy the current branch to Apple
 
## Git and source changes
- Create new vXX.x branch
- Update version number using `update_version.sh`
- Update Client/Info.plist MozWhatsNewTopic
- Update buddybuild_prebuild.sh uses of SENTRY_DSN_BETA_XXX (Why? We should stop this step)

## Sentry
- Create new product, like firefox-ios-200 for v20.0
- Grab the private DSN URL from that product, add it to BuddyBuild env for SENTRY_DSN_BETA_XXX

## App Store Connect
- Ensure release is set to use a 7-day rollout
- Copy translations from SUMO what's new for a given version.

## Security Advisories
### Setup
- git clone git@github.com:mozilla/foundation-security-advisories-private.git 
- git clone https://github.com/tomrittervg/secadv.git
- cd secadv && cp apikey-example.py apikey.py
- Go to https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey and create an API key. Paste it in apikey.py
### Checking for Advisories
- cd ../secadv
- ./ios_advisory (version)

