> **NOTE:** If there is anything in this document that is not clear, is incorrect, or that requires more detail, please file a request through [Bugzilla](https://bugzilla.mozilla.org/enter_bug.cgi?product=Firefox%20for%20iOS&component=Telemetry). Also feel free to submit corrections or additional information.

Firefox for iOS uses Mozilla's own [Telemetry](https://gecko.readthedocs.io/en/latest/toolkit/components/telemetry/telemetry/index.html) service for anonymous insight into usage of various app features. This event tracking is turned on by default for Firefox for iOS (opt-out).

The app uses Mozilla's own framework linked into Firefox for iOS and a [data collection service](https://wiki.mozilla.org/Telemetry) run by Mozilla. The framework is open source and MPL 2.0 licensed. It is hosted at [https://github.com/mozilla-mobile/telemetry-ios](https://github.com/mozilla-mobile/telemetry-ios). Firefox for iOS pulls in an unmodified copy of the framework via [Carthage](https://github.com/Carthage/Carthage).

## Telemetry Pings

The Telemetry framework collects and sends two types of pings to Mozilla's Telemetry backend:

* A *Core Ping* with basic system info and usage times.
* An *Event Ping* with details about user preferences and UI actions with timestamps relative to the app start time.

The messages are also documented below in more detail of what is sent in each HTTP request. All messages are posted to a secure endpoint at `https://incoming.telemetry.mozilla.org`. They are all `application/json` HTTP `POST` requests. Details about the HTTP edge server can be found at [https://wiki.mozilla.org/CloudServices/DataPipeline/HTTPEdgeServerSpecification](https://wiki.mozilla.org/CloudServices/DataPipeline/HTTPEdgeServerSpecification).

### Core Ping

#### Request

```
tz:                 -240
sessions:           1
durations:          1
searches:
  suggestion.google: 13
  listitem.google:   7
  actionbar.google:  4
clientId:           610A1520-4D47-498E-B20F-F3B46216372B
profileDate:        17326
v:                  7
device:             iPad
defaultSearch:      google
locale:             en-US
seq:                1
os:                 iOS
osversion:          11.1
created:            2017-12-12
arch:               arm64
```

These parameters are documented at [https://firefox-source-docs.mozilla.org/toolkit/components/telemetry/telemetry/data/core-ping.html](https://firefox-source-docs.mozilla.org/toolkit/components/telemetry/telemetry/data/core-ping.html).

#### Response

If the ping was received successfully, the server responds with an HTTP `200` status code.

### Event Ping

#### Request

```
tz:            -240
seq:           1
os:            iOS
created:       1497026730320
clientId:      2AF1A5A8-29B3-44B0-9653-346B67811E99
osversion:     11.2
settings:
  BlockAds:    true
  BlockSocial: false
},
v:             1
events:
  [ 2147, action, type_query, search_bar   ]
  [ 2213, action, type_url,   search_bar   ]
locale:        en-US
```

These parameters are documented at [https://firefox-source-docs.mozilla.org/toolkit/components/telemetry/telemetry/collection/events.html](https://firefox-source-docs.mozilla.org/toolkit/components/telemetry/telemetry/collection/events.html).

You can find the full list of Event Pings sent by Focus [here](https://github.com/mozilla-mobile/focus-ios/blob/master/Blockzilla/TelemetryIntegration.swift).

#### Response

If the ping was received successfully, the server responds with an HTTP `200` status code.

## Events

The event ping contains a list of events ([see event format on readthedocs.io](https://firefox-source-docs.mozilla.org/toolkit/components/telemetry/telemetry/collection/events.html)) for the following actions:

### Sessions

| Event                                    | category | method     | object | value  |
|------------------------------------------|----------|------------|--------|--------|
| Start session (App is in the foreground) | action   | foreground | app    |        |
| Stop session (App is in the background)  | action   | background | app    |        |

### Browsing

| Event                                  | category | method                | object          | value         | extras     |
|----------------------------------------|----------|-----------------------|-----------------|---------------|------------|
| URL entered                            | action   | type_url              | search_bar      |               |            |
| Paste and Go                           | action   | click                 | paste_and_go    |               |            |
| Search hint clicked ("Search for ..")  | action   | select_query          | search_bar      |               |            |
| Focus opened from extension            | action   | opened_from_extension | app             |               |            |
| User opened external link from Focus   | action   | open                  | request_handler | external link |            |
| User cancelled opening external link   | action   | cancel                | request_handler | external link |            |
| User clicked a new link on webpage     | action   | click                 | website_link    |               |            |
| Autofill popup is shown                | action   | show                  | autofill        |               |            |
| Autofill performed                     | action   | click                 | autofill        |               |            |

### Settings

| Event                          | category | method    | object                  | value | extras               |
|--------------------------------|----------|-----------|-------------------------|-------|--------------------------
| Setting changed                | action   | change    | setting                 | <key> | `{ "to": <value> }`  |
| Opened settings                | action   | click     | settings_button         |       |                      |
| Removed custom Domain          | action   | removed   | custom_domain           |       |                      |
| Reordered custom Domain        | action   | reordered | custom_domain           |       |                      |
| Changed custom Domain          | action   | change    | custom_domain           |       |                      |

### Tracking Protection

| Event                          | category | method    | object                     | value | extras               |
|--------------------------------|----------|-----------|----------------------------|-------|--------------------------
| Closed T.P. Drawer             | action   | close     | tracking_protection_drawer |       |                      |
| Opened T.P. Drawer             | action   | open      | tracking_protection_drawer |       |                      |
| T.P. Setting Changed           | action   | change    | tracking_protection_toggle |       | `{ "to": <value> }`  |

## Limits

* An event ping will contain up to but no more than 500 events
* No more than 40 pings per type (core/event) are stored on disk for upload at a later time
* No more than 100 pings are sent per day
