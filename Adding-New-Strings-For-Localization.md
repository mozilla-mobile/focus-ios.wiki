The process for adding new strings for localization in Focus is fairly straightforward.

* [Import the Locales ](https://github.com/mozilla-mobile/focus-ios/wiki/Importing-Locales#importing-new-locales) into your project, per  .

* Add new strings in UIConstants ([example](https://github.com/mozilla-mobile/focus-ios/commit/2e80b9e128173a576ba7049beb6f4c45185e5919)).

* Export the new strings via the following command:
    xcodebuild -exportLocalizations -localizationPath /tmp -project Blockzilla.xcodeproj -exportLanguage en

This command would export the 'en' localization.

* Copy over your changed xliff files into your local copy of the l10n repository (which you cloned in Step 1).

* Create a PR of your l10n changes and submit it to @flod and @delphine for review.