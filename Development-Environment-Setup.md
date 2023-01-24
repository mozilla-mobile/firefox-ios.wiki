This document describes how to setup a development environment for Firefox iOS that allows you to Build & Run this app on a device. It assumes you are a Mozillian with an account on the Mozilla Apple Developer portal.

## Requirements

 * An Intel or M1 Mac with the latest macOS 12 or 13.
 * A `@mozilla.com` Apple ID that has been added to Mozilla's Developer Account with the _Developer_ role and access to _Firefox iOS_.
 * An iOS device that has been registered in the Mozilla Developer Account. (TODO Is this a manual process or will _Automatic Code Signing_ actually take care of this?)

If you do not have a Developer account, work with your contact to set that up. You cannot use a _Free Personal Developer Account_ to work on _Firefox iOS_. The product uses app extensions, which only work in paid account. (You may be able to only work in the simulator - unknown)

## Steps

### 1. Install Xcode 14.1

The exact version matters here. You cannot build _Firefox for iOS_ with an older or newer Xcode release.

Xcode can be downloaded from [developer.apple.com/download/more](https://developer.apple.com/download/more/)

After installing Xcode, go to Settings/Account and add your `@mozilla.com` Apple ID. In the list of Teams & Roles you should see that you are now part of _Mozilla Corporation_ with the _Developer_ role. If you do not see this, reach out to your engineering manager to get that setup.

There is no need to install the command line tools as these are embedded in Xcode and can be activated with:

```
sudo xcode-select -s /Applications/Xcode.app
```

### 2. Install Brew and required dependencies.

Follow the instructions on [brew.sh](https://brew.sh/) to install HomeBrew and then install the following programs:

```
brew update
brew install carthage node python3
pip3 install virtualenv
```

### 3. Clone the project

```
git clone git@github.com:mozilla-mobile/firefox-ios.git
```

### 4. Bootstrap the project

```
cd firefox-ios
sh ./bootstrap.sh
```

This will build all the dependencies - it will take a while depending on what Mac you have.

### 5. Run the app in the simulator

Before running on a device, run the app in the simulator. If this works you are 75% there and know that your development environment is setup correctly, except for a few extra steps needed to run on a device. Run the _Fennec_ target on any simulator.

### 6. Build & Run on Device

At this point you should be able to select your iOS device and run the app on it.