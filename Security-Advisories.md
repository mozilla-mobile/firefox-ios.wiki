# Overview
This page documents the process to create security advisories for **Firefox** and **Focus** for iOS. If you're looking for what the advisories actually are; please go to this [webpage](https://www.mozilla.org/en-US/security/advisories/). 

The general process, omitting getting access and first time setup is to:
- Check for advisories (resolved bugs) for current release versions
    - This is where we make sure the Bugzilla ticket has the required information and tagged properly.
- Generate the YAML file for the advisory
- Create a PR on the private repo

## Publishing Schedule
Security advisories should be published (submitted to the private repro, as discussed below) by the end of the week for each release candidate. Release candidate dates (along with other important milestones for each release) can be found on the [iOS section of each release on whattrainisitnow](https://whattrainisitnow.com/).

## Firefox vs. Focus
The process for Firefox and Focus tickets is largely identical. You will generate separate YAML files for Focus and/or Firefox (if needed) containing the fixes for those products. Instructions for using the ios_advisories script for Firefox / Focus are detailed further below.

# First-time Setup
### Access and roles
To be able to do a security advisories, you'll need specific accesses and roles. 
- You'll need to be part of either Mozilla or Mozilla-mobile GitHub org. You can check if you are part of a group directly on your [GitHub Settings](https://github.com/settings/organizations).
- Add your GitHub identity verified on [PeopleMo](https://people.mozilla.org/). You can add your GitHub identity directly on your PeopleMo profile page.
- As of 2026/11, message @sfriedberger on Slack to ask for access to https://github.com/mozilla/foundation-security-advisories-private.git

### Github Repo
- git clone https://github.com/mozilla/foundation-security-advisories-private.git
- git clone https://github.com/tomrittervg/secadv.git
- cd secadv && cp apikey-example.py apikey.py
- Go to https://bugzilla.mozilla.org/userprefs.cgi?tab=apikey and create an API key. Paste it in apikey.py by keeping the leading and trailing ".

### Python virtual environment
Running security advisories script requires a python script. This is done easily by installing requirements in a virtual environment. There's more than one way to do this, but here's one:
- Install virtual environment with `pip3 install virtualenv`. If you have issues in your path and virtualenv is not found, you can try to uninstall and reinstall again with sudo.
- Navigate to the root of the secadv project
- Create virtual environment with `virtualenv -p python3 secadv-env`
- Activate the virtual environment with `source secadv-env/bin/activate`
- Install project requirements with `pip install requests`
- Each time you wanna run the security advisories you'll have to activate the virtual environment first

# Creating & Publishing Advisories

_Note: this process is currently in flux, as the original repo hosting the Python scripts has been removed and the security team is moving towards a more automated process. Please ping Matt R. or the Mozilla security team for questions in the interim, the wiki will be updated with new instructions as soon as the process is clarified. (5/20/26)_

### Checking for Bugzilla tickets

1. Make sure that the security bugs have an updated tracking flag with the correct version number. If the flag doesn't exists for the particular version, you can check in with the #release-coordination people. If you have admin access you can do the change on the [admin page](https://bugzilla.mozilla.org/page.cgi?id=tracking_flags_admin_list.html).
2. Navigate to the root of the secadv project
3. Activate your virtual environment with `source secadv-env/bin/activate`
4. Run the python script twice, once for Firefox and once for Focus, to generate the YAML
    - Format: `./ios_advisories.py [version] --product [firefox|focus]` 
    - Example for Focus v99.0 `./ios_advisories.py 99.0 --product focus`
    - Example for Firefox v99.1 `./ios_advisories.py 99.1 --product firefox`
5. If there are no bugs for a particular product (not uncommon for Focus) you can simply skip the advisories for that app

### Resolving missing advisory.txt
1. Create this file following the [documentation](https://wiki.mozilla.org/Security/Firefox/Security_Bug_Life_Cycle/Security_Advisories#Write_the_advisories)
2. Attach it to the bug

### Resolving missing CVEs
- If the Bugzilla is missing a CVE (Common Vulnerabilities and Exposures) number, ask Matt R. (iOS team) or request in #release-coordination for a CVE  number: `@dveditz @sfriedberger I need a CVE for https://bugzilla.mozilla.org/show_bug.cgi?id=xxx`
- In some cases, you may have tickets that have not been assigned a CVE deliberately but still need to be included (by manually referencing an existing CVE). **If needed, you can force the script to output the YAML regardless of the missing CVE(s) by passing `--yaml force`.**
- For steps to generate CVEs yourself, see Generating CVEs (bottom)

### Generate Advisory
1. Navigate to the root of the foundation-security-advisories-private project
2. Be sure to switch back to `main` branch (if needed), and pull the latest changes from remote
3. Create virtual environment for this repository as it was done for secadv project
4. Install project requirements with `pip install -r requirements.txt`
5. Install local dependencies with `pip install ./`

### Create the YML file
1. Find the latest .yml file present in the announcement folder `ls announce/YEAR`
    - **Important note**: this process for identifying which MFSA file number to use is currently in flux. Right now we have other teams which will create branches (though not necessarily PRs) which "reserve" MFSA file numbers. Those files will not always be reflected immediately in the private repo's latest `main` branch.
    - The current advice from Tom for dealing with this potential conflict is:
        - _"If it's less than a week before release reach out to me or whoever is on advisory duty to figure out what number to use so you don't step on each other.  The day before release there will probably be a branch adv-NNN in the private repo with that release's advisories."_
2. Navigate to the root of the secadv project and activate the virtual environment
3. Pipe the sec-advisories script output to a file. Example: `./ios_advisories.py [args] > ../foundation-security-advisories-private/announce/2024/mfsa2024-<xx>.yml`. This will output the python results inside the yml file.

Hopefully there are no errors. If it has errors and you need help, contact the [sec-team].

### Double check the file
1. `less ../foundation-security-advisories-private/announce/2024/mfsa2024-<xx>.yml`
2. Update the date in the file (labeled with 'FIXME'), or else check_advisories.py will fail. This date needs to be the date of the release.  If you don't have the date you can put a placeholder until you have it. When you have the final date you can commit it.
3. Update the MFSA number in the comment at the top of the file to match the number in the file name
4. Confirm it makes sense and adheres to the norms (https://wiki.mozilla.org/Security/Firefox/Security_Bug_Life_Cycle/Security_Advisories#Review_it_yourself)
5. `cd ../foundation-security-advisories-private/foundation_security_advisories`
6. `./check_advisories.py --all`
    - Be sure to avoid special characters in the advisory markup text. The above script should check for any inaccuracies and warn you if the advisory text contains invalid characters.

### Add and commit the file
1. Create a new branch for your changes (e.g. `<your_initials>/firefox-130`)
2. Add the newly-added YAML file, and commit it (e.g. `Advisories for Firefox iOS v130`)
3. Create a PR ([repo](https://github.com/mozilla/foundation-security-advisories-private/)) with the new file, tagging @sfriedberger and/or @dveditz for review (e.g. `Security advisories for Firefox iOS v130`)
    - Be sure to target the `advXXX` branch for the given release version (for example, `adv130` for v130).

### Deactivate the virtual environment
The initial step above will drop you into a Python virtual environment. To exit out of this, simply run `deactivate` in your shell. 

## Generating CVEs
Typically you will not need to generate CVEs yourself, instead you can ping an existing team member and ask for one (see 'Resolving CVEs' above). 

### Tooling Setup
1. You will need to obtain the CVE credentials (security keys) for the Mozilla org. These will be in a .sh script which runs a series of `export` commands
2. Download the https://github.com/RedHatProductSecurity/cvelib repo and install the tools using the instructions on the README (you may need to `brew install pipx`)
4. Ensure your credentials have been exported to your current shell environment (e.g. run `source <credentials sh file>` and then check they're set by running `env`). You can run `cve org` to double-check that things are setup correctly.

### Creating a CVE
1. Generate a CVE by running `cve reserve`
2. Add this CVE to the `alias` field of the Bugzilla ticket


### Troubleshooting
- If you're prompted for your credentials or API, make sure you've run `source <credentials file>` (ex: `source cve_details_no_bugzilla.sh`, while in the root directory of the `cvelib-master` repository)

Note: if for some reason a CVE isn't used, it should not be ignored/discarded. Reach out to the security team, so that it can be tracked and reused later.

# Publication
Generally for iOS no further action should be needed. Once the private repo PR with the iOS advisories is merged, the release management team will handle the process of publishing the public announcement. If for some reason the advisory was created outside the normal release cycle schedule, you can ping #release-coordination to ask for the advisory to be made public (tag @sfriedberger @dveditz for visibility).

