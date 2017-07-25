The process for adding new strings for localization in Focus is fairly straightforward.

1. [Import the Locales ](https://github.com/mozilla-mobile/focus-ios/wiki/Importing-Locales#importing-new-locales) into your project, per  .

2. Add new strings in UIConstants ([example](https://github.com/mozilla-mobile/focus-ios/commit/2e80b9e128173a576ba7049beb6f4c45185e5919)).

3. Export the new strings via the following command:

`xcodebuild -exportLocalizations -localizationPath /tmp -project Blockzilla.xcodeproj -exportLanguage en`

The last argument specifies that only the 'en' locale would be generated.

4. Copy over your changed xliff files into your local copy of the l10n repository (which you cloned in Step 1).

5. Create a PR of your l10n changes and submit it to @flod and @delphine for review.