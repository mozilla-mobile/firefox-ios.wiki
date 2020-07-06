- vnc to L10N machine: vnc://208.52.161.194. This has Xcode 8 which is needed (why?) to do the export process
- Make sure to checkout Firefox iOS repo before doing any of this as ios-l10n-scripts goes inside firefox-ios repo
- checkout https://github.com/mozilla-mobile/ios-l10n-scripts.git 
- ios-l10n-scripts/export-locales-firefox.sh (this checks out firefoxios-l10n)
- do a PR for changes to firefoxios-l10n - https://github.com/mozilla-l10n/firefoxios-l10n

While in the box: 
rm -rf /firefoxios-l10n

Basic Steps for git push: 
- Clear the credentials: git config --local credential.helper ""
- Add your remote from forked repo: git remote add update https://YOUR_REMOTE_URL
- Push the branch: git push update YOUR_BRANCH_NAME
- If you are using 2-FA then make sure to generate a token instead of your password and give it repo read / write at https://github.com/settings/tokens (check off `repo`, `read: packages`, `write: packages`, which worked for me.) Copy that token, then when prompted, enter your username, and at the password prompt use the token. 
- Make PR towards firefoxios-l10n and make sure to check that there are changes for the string. 
Ex PR - https://github.com/mozilla-l10n/firefoxios-l10n/pull/92  