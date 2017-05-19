# Uploading a Firefox 8.0 Beta to TestFlight

* Go to the BuddyBuild dashboard and select the `v8.x` build that you would like to publish
* Select the *Firefox Beta* tab on that page and hit *Download IPA* and *Download dSYM*
* Archive these files, keep them around

## Resigning and Uploading the application

```
cd ~/Documents/Resigning/
cp ~/Downloads/Firefox\ Beta-NNNN.NNNN.ipa FirefoxBeta-NNNN.ipa
./resigner.sh FirefoxBeta-NNNN.ipa profiles org.mozilla.ios.FirefoxBeta \
    43AQ936H96 "iPhone Distribution: Mozilla Corporation (43AQ936H96)" true
fastlane pilot upload --username sarentz@mozilla.com \
    --skip_waiting_for_build_processing --skip_submission FirefoxBeta-NNNN.ipa
```

## Uploading Symbols

```
cd ~/Documents/Symbols
mkdir NNNN
cd NNNN
tar xvfz ~/Downloads/Firefox\ Beta-NNNN.NNNN.tar.gz
export SENTRY_URL=https://sentry.prod.mozaws.net/
export SENTRY_TOKEN=YOUR_SECRET_TOKEN_HERE
sentry-cli-Darwin-x86_64 --log-level=debug --auth-token $SENTRY_TOKEN \
    upload-dsym --org operations --project firefox-ios-rk dSYMS
```

## Uploading iOS Symbols

None of this is awesome:

```
cd ~/Documents/Symbols
mkdir tmp
cd tmp
pip install symsynd==1.3.0
pip install click
wget https://github.com/getsentry/symsynd/archive/1.3.0.tar.gz
tar xvfz 1.3.0.tar.gz
```

Generate ZIP files with iOS symbols:

```
python symsynd-1.3.0/extract-all.py --sdk iOS ~/Library/Developer/Xcode/iOS\ DeviceSupport/10.2.1\ \(14D27\)
python symsynd-1.3.0/extract-all.py --sdk iOS ~/Library/Developer/Xcode/iOS\ DeviceSupport/10.3.1\ \(14E304\)
python symsynd-1.3.0/extract-all.py --sdk iOS ~/Library/Developer/Xcode/iOS\ DeviceSupport/10.3.2\ \(14F89\)
```

Installing the symbols:

Unclear where this needs to happen. I think on the server?

```
sentry dsym import-system-symbols *.zip
```
