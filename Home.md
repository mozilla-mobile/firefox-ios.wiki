# Overview

Welcome to the Firefox iOS Wiki! 
This space is for contributors and maintainers to find technical documentation, development guides, and project resources.

## 🚀 Getting Started

- [Build Instructions](https://github.com/mozilla-mobile/firefox-ios/blob/main/firefox-ios/README.md#building-the-code)
- [Contribution Guidelines](https://github.com/mozilla-mobile/firefox-ios/blob/main/CONTRIBUTING.md)
- [Pull Requests](https://github.com/mozilla-mobile/firefox-ios/blob/main/CONTRIBUTING.md#pull-requests)
- [Naming PRs](https://github.com/mozilla-mobile/firefox-ios/wiki/Pull-Request-Naming-Guide)

## 🏗 Architecture
- [Architecture](https://github.com/mozilla-mobile/firefox-ios/wiki/Architecture)
- [Application Code Overview](https://github.com/mozilla-mobile/firefox-ios/wiki/Application-code-overview)
- [Application Features Overview](https://github.com/mozilla-mobile/firefox-ios/wiki/Application-features-overview)
- [UI Component Library](https://github.com/mozilla-mobile/firefox-ios/wiki/UI-Component-Library)
- [Navigation & Coordinators](https://github.com/mozilla-mobile/firefox-ios/wiki/Navigation-&-Coordinators)
- [Application Services dependency for Developers](https://github.com/mozilla-mobile/firefox-ios/wiki/Application-Services-for-the-iOS-Developer)

### Redux
- [Redux](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux)
- [How to implement](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux-%E2%80%90-How-to-Implement)
- [Guidelines + FAQs](https://github.com/mozilla-mobile/firefox-ios/wiki/Redux-Guidelines---FAQs)

## 🔧 Development
This section outlines day-to-day development practices — coding guidelines, testing, debugging, and CI tools — to help contributors write consistent, reliable, and maintainable code.
- [Code Style](https://github.com/mozilla-mobile/firefox-ios/wiki/Code-Style)
- [How to use SwiftUI](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-use-SwiftUI)
- [How to use Swift Concurrency](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-use-Swift-Concurrency)
- [A Brief Overview of Accessibility](https://github.com/mozilla-mobile/firefox-ios/wiki/A-Brief-Overview-of-Accessibility)
- [Theming System and Themeable Protocol](https://github.com/mozilla-mobile/firefox-ios/wiki/Theming-system)

### Localization
- [How to add and modify Strings](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-add-and-modify-Strings)
- [Import and Export with Localization Tools](https://github.com/mozilla-mobile/firefox-ios/wiki/Localization-Process)

### Logging
- [Logging Strategy](https://github.com/mozilla-mobile/firefox-ios/wiki/Logging-Strategy)
- [How to get your device logs](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-get-your-device-logs)
- [How to get your device database](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-get-your-browser-DB-off-the-device)

### Telemetry
- [Adding Glean Telemetry Events and Metrics](https://github.com/mozilla-mobile/firefox-ios/wiki/Adding-Glean-Telemetry-Events-and-Metrics)
- [Testing Glean](https://github.com/mozilla-mobile/firefox-ios/wiki/Glean-testing)

### Nimbus
- [What's a Nimbus](https://github.com/mozilla-mobile/firefox-ios/wiki/Nimbus-&-Experiments)
- [Nimbus Features](https://github.com/mozilla-mobile/firefox-ios/wiki/Nimbus-Features)
- [Feature Flags](https://github.com/mozilla-mobile/firefox-ios/wiki/Feature-Flags)

### Webviews
- [How to work on the WebEngine](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-work-on-the-WebEngine-project)
- [How to trigger WKUIDelegate methods](https://github.com/mozilla-mobile/firefox-ios/wiki/How-to-trigger-different-WKUIDelegate-methods)
- [Run local server to test websites locally](https://github.com/mozilla-mobile/firefox-ios/wiki/Run-local-server-to-test-websites-locally)
- [WKWebView navigation and security considerations](https://github.com/mozilla-mobile/firefox-ios/wiki/WKWebView-navigation-and-security-considerations)

### Feature Overviews
The documentation found here is best thought of as an informative mental map of the feature discussed, rather than a complete breakdown of the code; for that, you should dig into the code itself. However, these documents will allow you to understand the ideas and intentions behind how some features were designed, and how to use them easily.

- [Contextual Feature Recommender](https://github.com/mozilla-mobile/firefox-ios/wiki/Contextual-Feature-Recommender)
- [Enhanced Tracking Protection](https://github.com/mozilla-mobile/firefox-ios/wiki/Enhanced-Tracking-Protection-(ETP))
- [Search Engines](https://github.com/mozilla-mobile/firefox-ios/wiki/Search-Engines-in-Fx-IOS)
- [Top Sites/Shortcuts](https://github.com/mozilla-mobile/firefox-ios/wiki/How-do-Top-Sites-(Shortcuts)-work%3F)
- [Sponsored tiles](https://github.com/mozilla-mobile/firefox-ios/wiki/Sponsored-tiles)
- [Wallpapers](https://github.com/mozilla-mobile/firefox-ios/wiki/Wallpapers)
- [Notification Service](https://github.com/mozilla-mobile/firefox-ios/wiki/Notification-Service-and-Push)

### Technical topics
This section covers specialized technical guides on frameworks, workflows, and patterns in Firefox iOS — from `BrowserKit` and Window Management to benchmarking and `NotificationCenter` usage.
- [Working with BrowserKit](https://github.com/mozilla-mobile/firefox-ios/wiki/Working-with-BrowserKit)
- [Feature Branch Workflow](https://github.com/mozilla-mobile/firefox-ios/wiki/Feature-Branch-Workflow)
- [Event Queue](https://github.com/mozilla-mobile/firefox-ios/wiki/Event-Queue)
- [Window Management](https://github.com/mozilla-mobile/firefox-ios/wiki/Window-Management)
- [When to use extensions](https://github.com/mozilla-mobile/firefox-ios/wiki/When-To-Use-Extensions)
- [Simulating Default Browser Behavior in Debug Mode](https://github.com/mozilla-mobile/firefox-ios/wiki/Simulating-Default-Browser-Behavior-in-Debug-Mode-%E2%80%90-Guide)
- [Code Benchmarking](https://github.com/mozilla-mobile/firefox-ios/wiki/Code-Benchmarking)
- [Notifiable Protocol](https://github.com/mozilla-mobile/firefox-ios/wiki/Notifable-Protocol-and-the-NotificationCenter)

## 📦 Releases
- [Release checklist](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-Checklist)
- [Bitrise overview](https://github.com/mozilla-mobile/firefox-ios/wiki/Bitrise-Overview)
- [Retry Bitrise Pipeline](https://github.com/mozilla-mobile/firefox-ios/wiki/Retry-Bitrise-Pipeline)
- [Release & Nightly CI workflows](https://github.com/mozilla-mobile/firefox-ios/wiki/Release-&-Nightly-CI-Workflows)
- [Health Monitoring](https://github.com/mozilla-mobile/firefox-ios/wiki/Health-Monitoring)
- [Requesting an uplift to a release branch](https://github.com/mozilla-mobile/firefox-ios/wiki/Requesting-an-uplift-to-a-release-branch)

### CI system - Bitrise
- [Bitrise General Overview](https://github.com/mozilla-mobile/firefox-ios/wiki/Bitrise-Overview)
- [Bitrise Builds & Pipelines - How to Rebuild](https://github.com/mozilla-mobile/firefox-ios/wiki/Retry-Bitrise-Pipeline)

### Crash Reporting
- [Sentry](https://github.com/mozilla-mobile/firefox-ios/wiki/Crash-Reporting-with-Sentry)

## 🧪 Testing
### Unit tests
- [Why and how to write Unit tests](https://github.com/mozilla-mobile/firefox-ios/wiki/Why-and-how-to-write-unit-tests)
- [Unit Test Guidelines](https://github.com/mozilla-mobile/firefox-ios/wiki/Unit-Tests-Guidelines)
- [Feature Flag Unit Testing](https://github.com/mozilla-mobile/firefox-ios/wiki/Feature-Flags#unit-testing-with-feature-flags)
- [Mocking Redux Middlewares](https://github.com/mozilla-mobile/firefox-ios/wiki/Unit-Tests-Guidelines#mocking-the-store)
- [Telemetry Unit Testing](https://github.com/mozilla-mobile/firefox-ios/wiki/Glean-testing#unit-testing-glean-telemetry)

### UI tests
- [Writing your first XCUI test](https://github.com/mozilla-mobile/firefox-ios/wiki/Writing-a-first-XCUI-test-from-the-scratch)
- [Screenshot Tests](https://github.com/mozilla-mobile/firefox-ios/wiki/Screenshot-Tests)
- [FxScreenGraph and XCUITest](https://github.com/mozilla-mobile/firefox-ios/wiki/FxScreenGraph-and-XCUITest)
- [Sync Integration Tests](https://github.com/mozilla-mobile/firefox-ios/wiki/Sync-Integration-Tests)
- [Automated UI Testing](https://github.com/mozilla-mobile/firefox-ios/wiki/Automated-UI-Tests)
- [Performance Tests](https://github.com/mozilla-mobile/firefox-ios/wiki/Performance-Tests)

### Other
- [QA Testing Process](https://github.com/mozilla-mobile/firefox-ios/wiki/QA-Testing-Process)
- [Firefox iOS Test Types](https://github.com/mozilla-mobile/firefox-ios/wiki/Firefox-iOS-Test-Types)
- [Manual testing](https://github.com/mozilla-mobile/firefox-ios/wiki/Run-local-server-to-test-websites-locally)

