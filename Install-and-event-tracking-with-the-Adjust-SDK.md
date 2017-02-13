> **If there is anything in this document that is not clear, is incorrect, or that requires more detail, please file a request through a [Github](https://github.com/mozilla-mobile/focus/issues) or [Bugzilla](https://bugzilla.mozilla.org/enter_bug.cgi?product=Focus&component=General). Also feel free to submit corrections or additional information.**

Focus (and Klar) track certain types of installs using a third party install tracking framework called Adjust. The intention is to determine the origin of Focus installs by answering the question, “Did this user on this device install Focus in response to a specific advertising campaign performed by Mozilla?”

The Adjust framework is also used to collect basic usage data. For example how many people enable the Safari Content Blocker that is part of Focus. This allows Mozilla to improve the application based on how people use the application.

The framework consists of a software development kit (SDK) linked into Focus and a data-collecting Internet service backend run by the German company [adjust GmbH](https://www.adjust.com). The Adjust SDK is open source and MIT licensed. It is hosted at [github.com/adjust/ios-sdk](https://github.com/adjust/ios_sdk). Focus pulls in an unmodified copy of the SDK via Carthage. The [Cartfile](https://github.com/mozilla-mobile/focus/blob/master/Cartfile) contains the version of the framework that is being used. The SDK is documented at https://docs.adjust.com.

## Adjust Integration

The Adjust framework is abstracted via the [AdjustIntegration](https://github.com/mozilla-mobile/focus/blob/master/Blockzilla/AdjustIntegration.swift) class. All interaction with Adjust happens via this class.

## Adjust Messages

The Adjust SDK collects and sends two types of messages to the Adjust backend:

* At the start of a new application session, a *Session Message* is sent with basic system info and how often the app has been used since the last time.
* For specific user interface elements, an *Event Message* is sent

The messages are documented below in more detail of what is sent in each HTTP request. There are also links to the source code to show where things happen.

All messages are posted to a secure endpoint at `https://app.adjust.com`. They are all `application/x-www-form-urlencoded` `POST` request. Below you can find both requests (what Focus sends to Adjust) and the responses (that Adjust returns to Focus).

### Session Message

#### Request

```
bundle_id:               org.mozilla.ios.Focus
tracking_enabled:        0
language:                en
country:                 CA
app_version:             0
device_name:             iPad6,3
cpu_type:                CPU_SUBTYPE_ARM64_V8
app_version_short:       2.0
needs_response_details:  0
ios_uuid:                7B7B1164-A403-4E6E-A303-38571958EB33
attribution_deeplink:    1
session_count:           1
os_name:                 ios
event_buffering_enabled: 0
persistent_ios_uuid:     F9E80AC5-C2E7-4330-B706-25E67D61D37C
idfv:                    8D452BFB-0692-4E8C-9DE0-7578486A872E
hardware_name:           J127AP
app_token:               xxxxxxxxxxxx
os_version:              10.1
environment:             production
created_at:              2016-11-10T20:34:39.720Z-0500
device_type:             iPad
idfa:                    00000000-0000-0000-0000-000000000000
sent_at:                 2016-11-10T20:34:39.787Z-0500
```

These parameters (including ones not exposed to Mozilla) are documented at https://partners.adjust.com/placeholders/

#### Response

If the application was successfully attributed to a specific campaign, details for that campaign are sent back as a JSON response:

```
{ "app_token": "xxxxxxxxxxxx",
  "adid": "00000000000000000000",
  "attribution" { "tracker_token": "xxxxxx",
                  "tracker_name": "Network::CAMPAIGN::ADGROUP::CREATIVE",
                  "network": "Network",
                  "campaign":"CAMPAIGN",
                  "adgroup":"ADGROUP",
                  "creative":"CREATIVE" } }
```

The application has no use for this information and ignores it.

### Event Message

#### Request

The event message is sent when an instrumented part of the user interface is used. 

```
bundle_id:               org.mozilla.ios.Focus
tracking_enabled:        0
language:                en
country:                 CA
app_version:             0
device_name:             iPad6,3
cpu_type:                CPU_SUBTYPE_ARM64_V8
app_version_short:       2.0
needs_response_details:  0
ios_uuid:                7B7B1164-A403-4E6E-A303-38571958EB33
attribution_deeplink:    1
event_count:             1
session_count:           1
os_name:                 ios
session_length:          15
event_buffering_enabled: 0
persistent_ios_uuid:     F9E80AC5-C2E7-4330-B706-25E67D61D37C
idfv:                    8D452BFB-0692-4E8C-9DE0-7578486A872E
hardware_name:           J127AP
app_token:               xxxxxxxxxxxx
os_version:              10.1
subsession_count:        1
environment:             production
time_spent:              15
created_at:              2016-11-10T20:34:54.650Z-0500
device_type:             iPad
event_token:             xxxxxx
idfa:                    00000000-0000-0000-0000-000000000000
sent_at:                 2016-11-10T20:34:54.670Z-0500
```

These parameters (including ones not exposed to Mozilla) are documented at https://partners.adjust.com/placeholders/

This message is very similar to the session message. It has an `event_token` parameter that contains the event code. Event codes are unique 6 letter strings. They are mapped to descriptive names in [Adjust-Focus.plist](https://github.com/mozilla-mobile/focus/blob/master/Blockzilla/Adjust-Focus.plist) and [Adjust-Klar.plist](https://github.com/mozilla-mobile/focus/blob/master/Blockzilla/Adjust-Klar.plist). That property list is read into the application by the [AdjustSettings](https://github.com/mozilla-mobile/focus/blob/master/Blockzilla/AdjustIntegration.swift#L36) class.

A commented list of events that are collected can be found in the [AdjustEventName](https://github.com/mozilla-mobile/focus/blob/master/Blockzilla/AdjustIntegration.swift#L8) enum, which is listed here for convenience:

> It is important to note that events are *counters*. Events do not contain any attributes. They only record how *often* something happens. For example, the `search` event does *not* report what the user searched for. It only increments the counter of how many searches were done. Also, Adjust combines all counters in a single global report, it is not possible to see per-user data.

```swift
enum AdjustEventName: String {
    // Introduced in Firefox Focus 2.0
    case browse = "Browse"                                     // When the user opens a url
    case search = "Search"                                     // When the user does a search
    case clear = "Clear"                                       // When the user erases the browsing history
    case openFirefox = "OpenInFirefox"                         // When the user opens the page in Firefox
    case openSafari = "OpenInSafari"                           // When the user opens the page in Safari
    case enableSafariIntegration = "EnableSafariIntegration"   // When the user enables the Safari blocklist
    case disableSafariIntegration = "DisableSafariIntegration" // When the user disables the Safari blocklist
    case enableBlockAds = "EnableBlockAds"                     // When the user enables Block Ad Trackers
    case disableBlockAds = "DisableBlockAds"                   // When the user disables Block Ad Trackers
    case enableBlockAnalytics = "EnableBlockAnalytics"         // When the user enables Block Analytics Trackers
    case disableBlockAnalytics = "DisableBlockAnalytics"       // When the user disabled Block Analytics Trackers
    case enableBlockSocial = "EnableBlockSocial"               // When the user enables Block Social Trackers
    case disableBlockSocial = "DisableBlockSocial"             // When the user disables Block Social Trackers
    case enableBlockOther = "EnableBlockOther"                 // When the user enables Block Other Content Trackers
    case disableBlockOther = "DisableBlockOther"               // When the user disables Block Other Content Trackers
    case enableBlockFonts = "EnableBlockFonts"                 // When the user enables Block Web Fonts
    case disableBlockFonts = "DisableBlockFonts"               // When the user disables Block Web Fonts
    // Introduced in Firefox Focus 3.0
    case openFirefoxInstall = "OpenFirefoxInstall"             // When the user opens the App Store page for Firefox
    case openSystemShare = "OpenSystemShare"                   // When the user opens the system share menu
}
```

#### Response

If the application was successfully attributed to a specific campaign, details for that campaign are sent back as a JSON response:

```
{ "app_token": "xxxxxxxxxxxx",
  "adid": "00000000000000000000",
  "attribution" { "tracker_token": "xxxxxx",
                  "tracker_name": "Network::CAMPAIGN::ADGROUP::CREATIVE",
                  "network": "Network",
                  "campaign":"CAMPAIGN",
                  "adgroup":"ADGROUP",
                  "creative":"CREATIVE" } }
```

The application has no use for this information and ignores it.

