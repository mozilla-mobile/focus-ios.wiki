# Focus iOS String Import / Export

This page explains the process of importing and exporting strings.

## Introduction

There are two independent processes related to localized strings:

 - String Import - Takes strings from pontoon and imports them into the project. This runs daily as an automated task through a GitHub Action.
 - String Export - To exports new strings from the app to the [https://github.com/mozilla-l10n/focusios-l10n](https://github.com/mozilla-l10n/focusios-l10n) repository. This is a manual process that generates a Pull Request.

Two scripts in the repository facilitate these processes:

 - [tools/import-strings.sh](https://github.com/mozilla-mobile/focus-ios/blob/main/tools/import-strings.sh)
 - [tools/export-strings.sh](https://github.com/mozilla-mobile/focus-ios/blob/main/tools/export-strings.sh)

See below how these are used.

## String Import

On a fixed daily schedule, the [focus-ios/.github/workflows/import-strings.yml](https://github.com/mozilla-mobile/focus-ios/blob/main/.github/workflows/import-strings.yml) workflow runs.

This script will do the following:

 - Check out the focus-ios project
 - Run the `tools/import-strings.sh` script
 - If any string files changed `(Blockzilla/*/*.lproj/* Blockzilla/*.lproj/*)`, create a Pull Request with those changes

When the Pull Request is created, CI will build it as usual. If there are no errors, the PR is automatically merged. This is done through a _Mergify_ rule in [.mergify.yml](https://github.com/mozilla-mobile/focus-ios/blob/main/.mergify.yml#L35).

## String Export

