
## Prerequisites

* Xcode 8.3.3
* Carthage
* Mozilla Corporation Distribution Certificates installed in your Keychain (ask Stefan)
* You are an Admin on the Developer Portal (Only Stefan & Susheel are currently)
* You are logged in to Xcode

## Setup

* `git clone git@github.com:mozilla-mobile/focus-ios.git`
* `cd focus-ios`
* `./checkout.sh`
* Edit `Adjust-Focus.plist` and put in the AppToken (ask Stefan)
* Check the `Info.plist` and make sure the `CFBundleShortVersionString` (3.x) and `CFBundleVersion` are good (usually for a new release, we leave the `CFBundleVersion` set to `1` and just increment the `CFBundleShortVersionString`).

## Building Focus

* Set the Active Scheme to *Focus / Generic iOS Device*
* Hit Shift-Command-K to do a full clean build
* Product -> Archive
* Open the Organizer, select the build you just made and hit *Upload to App Store...*

## Building Klar

* Set the Active Scheme to *Klar / Generic iOS Device*
* Hit Shift-Command-K to do a full clean build
* Product -> Archive
* Open the Organizer, select the build you just made and hit *Upload to App Store...*

When the builds have finished processing, both builds will be available through internal Test Flight (iTunes Connect Users). When QA has validated them, the build can be used for the App Store.

