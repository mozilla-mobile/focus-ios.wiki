## Requirements

- Xcode 8.3.3
- Mac Homebrew
- Go 1.8.x (`brew install go`)

## Importing Locales

First, clone both the Focus and the L10N repositories:

```
git clone git@github.com:mozilla-mobile/focus.git
git clone git@github.com:mozilla-l10n/focusios-l10n.git
```

Go into the Focus project and run the following command for every locale that you wish to update or import for the first time:

```
go run import-locales.go ../focusios-l10n/XX/focus-ios.xliff
```

If you want to import all available locales, you can do the following:

```
./import-locales.sh # imports ../focusios-l10n/{??,???,??-??}/focus-ios.xliff
```

but that is usually not recommended, since we only ship locales that are complete and approved.
