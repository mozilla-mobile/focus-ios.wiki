This page is meant as guidance for all future releases to ensure we do not forget any crucial steps. It is assumed that by this point you have already exported strings for l10n to localize, and tested thoroughly.


## Release Process

### New Major Release

The steps below describe how to create a new major release:

### 1. Make sure that the `main` branch reflects the product that we want to ship.

...

### 2. Create a new release branch

Create a release branch with the name `releases_vXX` where XX is the major version number we want to ship. This can be done through git CLI or IDE or simply on the GitHub website.

### 3. Set the version number

Set the version number to XX in the following files by modifying the `CFBundleShortVersionString` key. 

 - `Blockzilla/Info.plist`
 - `ContentBlocker/Info.plist`
 - `FocusIntentExtension/Info.plist`
 - `OpenInFocus.plist`

Commit this as `Version bump to XX.0`. [Example commit for the v35 release.](https://github.com/mozilla-mobile/focus-ios/commit/ef9848cabc36bdb866cc689f1dc527d4570ee7d9)

### 4. Create a GitHub Release

 - Tag: v35.0.0-rc.1
 - Branch: releases_v35
 - Name: Focus / Klar v35.0.0-rc.1
 - Description: "This is the first release candidate of Focus/Klar v35."
 - Prerelease: Yes
