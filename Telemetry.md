Telemetry
=========

This page describes the fields that we send in the *Core Ping*. The *Core Ping* is sent periodically when the app goes into the background. It is an opt-out telemetry ping that you can disable via *Settings* → *Send Anonymous Usage Data*.

The *Core Ping* is anonymized and cannot be connected to an individual user. Only aggregate data is used for reporting.

The full *Core Ping* can be seen at [Client/Telemetry/CorePing.swift](https://github.com/mozilla-mobile/firefox-ios/blob/master/Client/Telemetry/CorePing.swift)

defaultMailClient
-

The `defaultMailClient` field contains the URL scheme of the mail client that the user wants to use for `mailto:` links. It is used to measure usage of this feature, to see how effective feature promotion campaigns are and to report back to third-party mail clients what percentage of users is using their client.

*Duration:* There is no intent to remove this field.

defaultNewTabExperience
-

The `defaultNewTabExperience` field contains the name of the view that the user wants to see on new tabs. For example `History`, `Homepage` or `Blank`.  It is used to measure usage of this feature, to see how effective feature promotion campaigns are and to establish a baseline number for when we introduce the new *Activity Stream* features. 

*Duration:* There is no intent to remove this field.

defaultSearch
-

The `defaultSearch` field contains the `searchEngineID` for the preferred search engine. For example `duckduckgo` or `yahoo`. It is used for double accounting on search query revenue.

*Duration:* There is no intent to remove this field.
