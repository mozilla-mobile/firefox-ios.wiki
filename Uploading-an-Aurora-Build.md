> This is really only for Mozilla-internal use. We put a special *Enterprise* build online for Mozila employees.

Once you have a `FennecAurora-25.ipa` archive file, this is how to put it online:

```
BUILD=25
scp FennecAurora-$BUILD.ipa people.mozilla.org:/home/iosbuilds/builds/FennecAurora-$BUILD.ipa
ssh people.mozilla.org
chmod 644 /home/iosbuilds/builds/FennecAurora-$BUILD.ipa
```

```
cd /home/iosbuilds/

cp FennecAurora.plist FennecAurora-$BUILD.plist
vi FennecAurora-$BUILD.plist # Change references to build

cp index.html index-$BUILD.html
vi index-$BUILD.plist # Change references to build, update release notes
```

The files are symlinked, so to make the new ones current, just do:

```
ln -sf index-$BUILD.html index.html
ln -sf FennecAurora-$BUILD.plist FennecAurora.plist
```

(Note that the html file references `FennecAurora-$BUILD.plist`. We alias it to `FennecAurora.plist` because that is what the update check looks for.)

If you want to test before you make the new files current, just point your iOS device at `https://people.mozilla.org/iosbuilds/index-NN.html` and see if the install works.
