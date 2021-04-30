This document describes how to setup a development environment for Firefox iOS that allows you to Build & Run this app on a device. It assumes you are a Mozillian with an account on the Mozilla Apple Developer portal.

## Requirements

 * An Intel Mac. Firefox iOS does _not_ build on an M1 Mac yet.
 * A `@mozilla.com` Apple ID that has been added to Mozilla's Developer Account with the _Developer_ role to _Firefox iOS_.
 * An iOS device that has been registered in the Mozilla Developer Account. (TODO Is this a manual process or will _Automatic Code Signing_ manage this?)

## Steps

### 1. Install Xcode 12.4

The exact version matters. Older versions can be downloaded from [developer.apple.com/download]() There is no need to install the command line  tools. These are embedded in Xcode and can be activated with:

```
sudo xcode-select -s /Applications/Xcode.app
```

After installing Xcode 12.4, go to Settings/Account and add your `@mozilla.com` Apple ID. In the list of Teams & Roles you should see that you are now part of _Mozilla Corporation_ with the _Developer_ role. If you do not see this, reach out to your engineering manager to get that setup.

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

Before running on a device, run the app in the simulator. If this works you are 75% there and know that your development environment is setup correctly, except for running on a device. Run the _Fennec_ target on any simulator.

### 6. Update the entitlements

Firefox for iOS uses a special entitlement, `com.apple.developer.web-browser`, that allows it to become a default browser. Unfortunately this entitlement is not available during development. This means it needs to be removed from the [Client/Entitlements/FennecApplication.entitlements](https://github.com/mozilla-mobile/firefox-ios/blob/main/Client/Entitlements/FennecApplication.entitlements) file.

```diff
diff --git a/Client/Entitlements/FennecApplication.entitlements b/Client/Entitlements/FennecApplication.entitlements
index b8125913b..87db75f3a 100644
--- a/Client/Entitlements/FennecApplication.entitlements
+++ b/Client/Entitlements/FennecApplication.entitlements
@@ -2,8 +2,6 @@
 <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
 <plist version="1.0">
 <dict>
-    <key>com.apple.developer.web-browser</key>
-    <true/>
        <key>aps-environment</key>
        <string>development</string>
        <key>com.apple.security.application-groups</key>
```

It is important to not commit this change - it is only a local change.

### 7. Enable "Automatically Manage Signing"

For the following targets in the project:

 - Client
 - NotificationService
 - ShareTo
 - Today
 - WidgetExtension

Enable the _Automatically Manage Signing_ option for the *Signing (Fennec)* section. After changing this, it should look as follows:

![](https://i.imgur.com/vf0GxhL.png)

If it does not - if Xcode shows an error message, please contact your Engineering Manager to find out how to resolve it.

### 8. Build & Run on Device

At this point you should be able to select your iOS device and run the app on it.
