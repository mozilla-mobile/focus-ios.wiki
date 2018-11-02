(I fully realize that this is not ideal - The L10N tools of Xcode are not awesome. For Firefox iOS we have automated a lot of this. For Focus we are not there yet.)

## Requirements

- Xcode 9.1
- Mac Homebrew
- Go 1.8.x (`brew install go`)

## Introduction

The process for importing locales in Focus is unfortunately mostly manual. It has only been partially automated. It is a bit repetitive but since it is something we do not often, this may be fine for now.

## Importing New Locales

This is completely manual through Xcode:

- `git clone git@github.com:mozilla-mobile/focus-ios.git`
- `git clone git@github.com:mozilla-l10n/focusios-l10n.git`
- open Blockzilla.xcodeproj
- Select the Blockzilla project. Under the *Editor* menu you should now see *Import Localizations...*
- Select *Editor -> Import Localizations...* and pick the `focus-ios.xliff` file from the `focusios-l10n` repository that you want to import
- Xcode will show a diff editor to show you the differences between old and new localization. Since this is a new import, you can ignore all the *No Translation* errors and just hit *Import*.
- If you run a `git status now`, you should see that 4 `.lproj` directories have been added (in this case for `el`, Greek):
  - Blockzilla/el.lproj/
  - ContentBlocker/el.lproj/
  - ScreenshotTests/el.lproj/
  - XCUITest/el.lproj/
- If Xcode has not already, add these to git. You should see the following new files:
  - Blockzilla/el.lproj/InfoPlist.strings
  - Blockzilla/el.lproj/Localizable.strings
  - ContentBlocker/el.lproj/InfoPlist.strings
  - ScreenshotTests/el.lproj/InfoPlist.strings
  - XCUITest/el.lproj/InfoPlist.strings
- Edit the following three files:
  - `Blockzilla/el.lproj/InfoPlist.strings`: Remove the first entry `/* (No Commment) */ "CFBundleName" = "$(PRODUCT_NAME)";` - This gets imported incorrectly and should not be in that file.
  - `ContentBlocker/el.lproj/InfoPlist.strings`: Fully replace the contents with `/* No Strings */` and make sure there is a newline in that file.
  - Remove the entire OpenInFocus InfoPlist.strings file. This gets imported and should not be. Simply deleting the file solves a few problems.

Repeat this process for every new locale that you wish to import.

Commit these changes with a message like `New locales: el, af`


## Updating existing locales

Updating locales that are already in the project is a lot simpler fortunately.

Start by cloning the Focus iOS and the l10n project:
- `git clone git@github.com:mozilla-mobile/focus-ios.git`
- `git clone git@github.com:mozilla-l10n/focusios-l10n.git`

Install *Go* and one dependency that the `import-locales.go` command has:

```
brew install go
mkdir ~/go
go get github.com/st3fan/xliff
```

Go into the focus-ios folder:
```
cd focus-ios
```

Now run the following for every locale that you want to update:

```
go run import-locales.go ../focusios-l10n/el/focus-ios.xliff
```

The command will verify/validate the XLIFF file. It will refuse to import files that are incomplete or invalid. It will also refuse to import locales that are not yet part of the project. Follow the instructions above to import a new one. Repeat this process for every new locale that you wish to import.

It is also safe to run:

```
go run import-locales.go ../focusios-l10n/{??,???,??-??}/focus-ios.xliff 
```

(Works in Bash - not sure about other shells)

This will try to update all locales, skipping those that are incomplete, invalid or not first imported as described above.

The -allowIncomplete flag allows you to update the locale, even if it is incomplete.
```
./import-locales -allowIncomplete ../focusios-l10n/{??,???,??-??}/focus-ios.xliff
```

Commit these changes with a message like `Updated locales: el, af`

