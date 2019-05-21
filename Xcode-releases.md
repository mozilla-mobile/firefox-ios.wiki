# Old page: Scheduled for deletion #

There is always new Xcode releases coming and in order to get the project working on them, sometimes some changes/steps are needed.
The project is now working on Xcode 9.3.x and 9.4.x.

The Xcode 10 is already in beta. In order to get it working with this new version, following the next steps may help (tested with Xcode 10 beta 3):

1. sudo xcode-select -switch /Applications/Xcode10.app/Contents/Developer
2. carthage update --platform iOS --no-use-binaries
3. project clean and build

If that's not enough, please try running ./bootstrap and building the project again.

Be sure you are using the correct Xcode:
xcodebuild -version

And that the commands line tools are the latest:
Xcode -> Preferences -> Locations -> Command Line Tools

If there are still some error, please let us know!
