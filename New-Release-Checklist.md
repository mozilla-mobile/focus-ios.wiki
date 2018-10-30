This page is meant as guidance for all future releases to ensure we do not forget any crucial steps. It is assumed that by this point you have already exported strings for l10n to localize, and tested thoroughly.

### Release Checklist
1. [Bump the version number update build numbers](https://github.com/mozilla-mobile/focus-ios/commit/b4dc4b32665070ab2a54efbcf32265469f7c0cfb)
2. [Import localization from l10n](https://github.com/mozilla-mobile/focus-ios/wiki/Importing-Locales)
3. Make sure link for "what's new" SUMO article is ready
    > It should live at: whats-new-focus-ios-MAJOR_VERSION_NUMBER (e.g. whats-new-focus-ios-7). The full string can be found [here](https://github.com/mozilla-mobile/focus-ios/blob/917f0bb61fd66cba26d33f0cc447acc00c0bfb62/Blockzilla/SupportUtils.swift#L18) where 'escaped topic' is the aforementioned string.
4. [Create a new GitHub release](https://github.com/mozilla-mobile/focus-ios/releases)
5. Upload the master build for Focus and Klar to iTunes Connect from the BuddyBuild Dashboard
