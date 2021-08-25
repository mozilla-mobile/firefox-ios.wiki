## Git and source changes
- Create new vXX.x branch/update existing branch
    - The branch naming convention... ROUX, UPDATE ME!
- Update version number using `sh update_version.sh XX.x` on the command line
- Update Client/Info.plist MozWhatsNewTopic - the last two digits in the `whats-new-ios-xx` string will be the version number. Dot releases use the same version number as the major release.

## Sentry
- Create new project in [Sentry](https://sentry-fm.prod.mozaws.net/mozilla/) named `firefox-ios-xxx`. (For v20.0, you would create `firefox-ios-200`, for example.)
- Grab the private DSN URL from that product (found in your newly created project > Settings > Client Keys), and use it to update BitRise secrets for SENTRY_DSN (found in the Workflow tab under Secrets)

## Bitrise
Do the following in both `main` and the version branch to be released. 
- Add trigger for release branch to run workflow 'xcode12-release-and-beta-nocache' in bitrise.yml. This can be done in BitRise, but is best done directly in the bitrise.yml file
- In `bitrise.yml`:
    - Search for `push_branch: v`. You should be in the `trigger_map` section.
    - Make sure you're editing the `xcode12-release-and-beta-nocache` workflow
    - Update the branch name to the new release branch name (ie. `v35.x` for version 35.0)

## Jira PI Request
[Example ticket](https://jira.mozilla.com/browse/PI-540)

## App Store Connect
- Ensure release is set to use a 7-day rollout
- Copy translations from SUMO what's new for a given version.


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

