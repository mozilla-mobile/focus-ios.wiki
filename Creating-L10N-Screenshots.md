Make sure you have the following tools installed:

* Xcode 8.3.3
* Carthage - `brew install carthage`
* Fastlane - `brew install ruby; gem install fastlane`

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
