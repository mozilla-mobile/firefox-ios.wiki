# Overview

:wave: Welcome to the Firefox iOS Wiki! 

Here you'll find documentation on a variety of topics pertaining to development for Firefox iOS. 

We are constantly striving to improve our documentation, but, like all development teams, have to balance that with getting stuff done. So some documentation you find here may be out of date. We try to mark what's out of date as so using the 📆❓ emoji, but, do check the date on a document to see how recently it's been updated, as that **may** indicate the status of the document. 

Also, if something is not listed, feel free to request it by opening an issue and tagging it using the `eng:documentation` label. But please be aware that this may not get completed in a timely manner.

## General

Here you'll find general topics about Firefox iOS. This is for documentation that is not related to other topics present in this document.

- [Application Services dependency for Developers](https://github.com/mozilla-mobile/firefox-ios/wiki/Application-Services-for-the-iOS-Developer)
- [Beginning Development](https://github.com/mozilla-mobile/firefox-ios/wiki/Developing-Firefox-for-iOS--🦊).
- [A Brief Overview of Accessibility](https://github.com/mozilla-mobile/firefox-ios/wiki/A-Brief-Overview-of-Accessibility)
- [Firefox iOS: Dear External Contributors](https://github.com/mozilla-mobile/firefox-ios/wiki/Firefox-iOS-contribution-(Starter-Guide)) 📆❓
- [Strings, `AccessibilityIdentifiers`, `ImageIdentitiers`](https://github.com/mozilla-mobile/firefox-ios/wiki/Strings,-%60AccessibilityIdentifiers%60,-%60ImageIdentifiers%60)

## Development Process

These things cover conventions that the Firefox iOS has agreed upon that are publicly facing.

### Working With GitHub
- [Feature Branch Workflow](https://github.com/mozilla-mobile/firefox-ios/wiki/Feature-Branch-Workflow)
- [Naming PRs](https://github.com/mozilla-mobile/firefox-ios/wiki/Pull-Request-Naming-Guide)

### Build & Release Pipeline
- [Release checklist](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist-(Devs))
- [Bitrise overview](https://github.com/mozilla-mobile/firefox-ios/wiki/Bitrise-General-Info) 📆❓
- [Fx-iOS Nightly & Release Setup](https://github.com/mozilla-mobile/firefox-ios/wiki/Firefox-iOS---Release---Nightly-CI-Workflow)

## Engineering Topics

Here you'll find articles discussing various engineering related topics.

### Feature Overviews

The documentation found here is best thought of as an informative mental map of the feature discussed, rather than a complete breakdown of the code; for that, you should dig into the code itself. However, these documents will allow you to understand the ideas and intentions behind how some features were designed, and how to use them easily.

- [Contextual Feature Recommender](https://github.com/mozilla-mobile/firefox-ios/wiki/Contextual-Feature-Recommender)
- [Enhanced Tracking Protection](https://github.com/mozilla-mobile/firefox-ios/wiki/Enhanced-Tracking-Protection-(ETP))
- [Search Engines on Fx-iOS](https://github.com/mozilla-mobile/firefox-ios/wiki/Search-Engines-in-Fx-IOS)
- [Telemetry](https://github.com/mozilla-mobile/firefox-ios/wiki/Adding-Glean-Telemetry-Events)
- [Top Sites/Shortcuts](https://github.com/mozilla-mobile/firefox-ios/wiki/How-do-Top-Sites-(Shortcuts)-work%3F)
- [Theming](https://github.com/mozilla-mobile/firefox-ios/wiki/Theming-system)
- [Wallpapers](https://github.com/mozilla-mobile/firefox-ios/wiki/Wallpapers)

### Protocol Overviews

As our application matures, we are moving towards standardizing how some code is written. Part of this is using protocols for certain common actions. These are the general protocols you should be aware of.

- [Notifiable](https://github.com/mozilla-mobile/firefox-ios/wiki/NotifableProtocol)
- [ReusableCell](https://github.com/mozilla-mobile/firefox-ios/wiki/ReusableCell)

### Localization
- [How to Use the Localization Tools](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process)

### Testing
- [Automated UI Testing](https://github.com/mozilla-mobile/firefox-ios/wiki/Automated-UI-Tests)

### Logging
- [Logging Strategy](https://github.com/mozilla-mobile/firefox-ios/wiki/Logging-Strategy)
- [How to get your device logs](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-get-your-device-logs)
- [How to get your Browser database off the device](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-get-your-browser-DB-off-the-device)

### Crash Reporting

Part of our team rituals is the reviewing of our crash logs in our weekly iOS engineering meetings. We take a look at Organizer and keep track of crashes that show up, that increase in severity, and that remain stable. Aside from that, we also use Sentry for crash reporting.

- [Sentry](https://github.com/mozilla-mobile/firefox-ios/wiki/Crash-Reporting-with-Sentry) 📆❓

## Archived Documents
- [Activity Stream Telemetry](https://github.com/mozilla-mobile/firefox-ios/wiki/Activity-Stream-Telemetry)
- [Dev Environment Setup **PRE SPM**](https://github.com/mozilla-mobile/firefox-ios/wiki/Development-Environment-Setup)