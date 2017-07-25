> **If there is anything in this document that is not clear, is incorrect, or that requires more detail, please file a request through a [Github](https://github.com/mozilla-mobile/firefox-ios/issues) or [Bugzilla](https://bugzilla.mozilla.org/enter_bug.cgi?product=Firefox+for+iOS&component=General).**

Firefox for iOS uses [Sentry]() for crash and exception reporting. This kind of reporting gives Mozilla invaluable insight as to why Firefox for iOS crashes or incorrectly behaves. It is one of the key methods we use to improve the product in terms of stability.

This page explains how Sentry works, how the various parts interact and what kind of data it sends back to Mozilla.

## High Level Summary

[Sentry](https://sentry.io) is an open source crash reporting and aggregation platform. Both the client SDK, [github.com/getsentry/sentry-cocoa](https://github.com/getsentry/sentry-cocoa), and the server, [github.com/getsentry/sentry](https://github.com/getsentry/sentry), are open source.

On the client side Sentry is invisible. There are no parts to interact with. It reports crashes and fatal errors back to Mozilla in the background. Sentry is enabled when the *Send Anonymous Usage Data* switch in the *Firefox for iOS* settings is enabled by the user. By default this switch is enabled, it is an *opt-out* mechanism.

On the server side there is a dashboard that the Firefox for iOS team uses to look at incoming crash reports. The dashboard lets us inspect the crash report in detail and for example see where in the application the crash happened, what version of the application was used and what version of iOS was active. Below is an overview of all the attributes that are part of a crash report.

The server is hosted and maintained by Mozilla. There are no third-parties involved, all crash reports to directly from Firefox for iOS to the Sentry server hosted by Mozilla.

## 
