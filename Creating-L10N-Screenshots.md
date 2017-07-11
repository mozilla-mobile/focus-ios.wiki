Make sure you have the following tools installed:

* Xcode 8.3.3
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
./screenshots.sh
```

If you want to run screenshots for just a specific locale, run the tool as follows:

```
./screenshots.sh nl,af,es
```

If no screenshots are generated, look at the log files in the screenshots directory:

```
sarentz@Risa ~/P/focus (master)> find screenshots -name \*.log
screenshots/20170710-2118/Focus/iPhone5s/snapshot.log
screenshots/20170710-2118/Focus/iPhone7Plus/snapshot.log
screenshots/20170710-2118/Klar/iPhone5s/snapshot.log
screenshots/20170710-2118/Klar/iPhone7Plus/snapshot.log
screenshots/20170710-2120/Focus/iPhone7Plus/snapshot.log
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
