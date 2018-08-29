# Adding new Strings

Update [UIConstants](https://github.com/mozilla-mobile/focus-ios/commit/2e80b9e128173a576ba7049beb6f4c45185e5919) with strings found with the [`strings-approved`](https://github.com/mozilla-mobile/focus-ios/issues?q=is%3Aissue+is%3Aopen+label%3Astrings-approved) label *for the current milestone*.

Notes: 
* Make sure to set the appropriate [version number](https://github.com/mozilla-mobile/focus-ios/pull/329/commits/e6158a0be6dc9aa16452e7d6a726c98722adeaf2). (If the last version bump was ~14 days ago, bump the version number by one dot-release. If you're still confused, ask @sdaswani or another Focus developer.)
* Check localization comments, making sure they explain what is going to replace placeholders if the string contains any.
* Remove the 'strings-approved' label once the strings have been added.
* Open a PR for the issue "Strings for [release-codename]" (open the issue if it doesn't already exist)

# Exporting strings for l10n

| Prerequisites |
| ----------------------------------------------------------------------------------- |
| You have [ios-l10n-scripts]( https://github.com/mozilla-mobile/ios-l10n-scripts) cloned into the same directory that has [focus-iOS](https://github.com/mozilla-mobile/focus-ios) (i.e., they are at the same level) - this clone *must* be named ios-l10n-scripts |
| `virtualenv` is installed on your system. Instructions: [here]( https://github.com/mozilla-mobile/firefox-ios-build-tools#setup) |
| Your PR  has been approved and you are working from `master` |
| The app version number is correct |
| You have a fork of [focusios-l10n](http://github.com/mozilla-l10n/focusios-l10n) to make PRs from |
| You have Xcode 9.1 installed and have used `xcode-select -s` to select the Xcode 9.1 tools. |

---

 1. From within the `focus-ios` directory run: `../ios-l10n-scripts/export-locales-focus.sh`
 2. `cd focusios-l10n`
 3. `git remote add <your username> git@github.com:<your username>/focusios-l10n.git`
 4. `git push <your username> <branch name>` The script automatically creates the branch for you. You just need to grab its name to push in this step.
 5. Create a PR of your l10n changes and submit it to @flod and @delphine for review

The first step will automatically:
* Clone [focusios-l10n](http://github.com/mozilla-l10n/focusios-l10n) inside the folder.
* Extract the `en` language using `xcodebuild` and copying the resulting XLIFF file over the existing `en-US` folder.
* Update all other locales, setting the right `target-language` attribute to `file` elements.
* Update the `templates` folder.
* Create a new branch and export every locale in a distinct commit.

# What the PR should look like ([example](https://github.com/mozilla-l10n/focusios-l10n/pull/15))

* Separate per locale commits, so you can actually browse the PR and each locale's diff without looking at all other languages.
* File elements inside XLIFF have target-language set properly for each locale (requires mapping).
* The en-US file contains translations for the en language.
* Templates is a clean file (without translations and target-languages attributes.



