Make sure you have the following tools installed:

* Xcode 12.5.1 
* Carthage - `brew install carthage`
* Fastlane - `brew install ruby; gem install fastlane`

Update Fastlane:

```
gem install fastlane # Do not use sudo. Instead, install ruby via brew, do not use the system Ruby
```

Run screenshots:

```
git clone git@github.com:mozilla-mobile/focus-ios.git
cd focus-ios
./checkout.sh
./l10n-screenshots.sh
```

If you want to run screenshots for just a specific locale, run the tool as follows:

```
./l10n-screenshots.sh nl,af,es
```

If no screenshots are generated, look at the log files in the screenshots directory:

```
sarentz@Risa ~/P/focus (master)> find screenshots -name \*.log
l10n-screenshots/locale/local/iPhone 11/snapshot.log
```

Sometimes the `SnapshotHelper.swift` file is outdated. This can be seen in the logs:

```
Your './ScreenshotTests/SnapshotHelper.swift' is outdated, please run `fastlane snapshot update`
```

You can fix this with:

```
fastlane snapshot update
```

You can then commit `ScreenshotTests/SnapshotHelper.swift` to the repository.

**Notes**: 

Currently screenshots are taken only for Focus, but that can be changed here: https://github.com/mozilla-mobile/focus-ios/blob/main/l10n-screenshots.sh#L39 by selecting KlarSnapshotTests schema.

The device used can be also modified in same script: https://github.com/mozilla-mobile/focus-ios/blob/main/l10n-screenshots.sh#L33

If you don't want to create the screenshots but check them, all generated on CI can be found in this link: https://firefox-ci-tc.services.mozilla.com/tasks/index/mobile.v2.focus-ios.l10n-screenshots.latest