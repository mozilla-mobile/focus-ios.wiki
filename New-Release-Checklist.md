This page is meant as guidance for all future releases to ensure we do not forget any crucial steps. It is assumed that by this point you have already exported strings for l10n to localize, and tested thoroughly.

## Branches & Tags

It is important to understand how we use branches and tags. Below is a description how their meaning within Firefox Focus and how we use them. In the Release Process section below there is more practical guidance on how and when to create branches and tags.

### Release Branches

For every major release we create a release branch like `releases_v34`. This branch is created from `main` at the point in time when we have decided that `main` reflects the changes we want in the upcoming release.

The release branch does not have to final, but ideally is _very_ close to final. A release branch is not meant to be a development branch but we can _uplift_ incidental changes to it. For example a patch to change a feature flag or a critical bugfix that was found.

The criteria for what can be _uplifted_ to a release branch need to be documented - for now assume: only critical patches.

Examples of release branches:

 - [`releases_v34`](https://github.com/mozilla-mobile/focus-ios/tree/releases_v34)
 - [`releases_v35`](https://github.com/mozilla-mobile/focus-ios/tree/releases_v35)

We have one release branch per major release. From that branch we can ship the initial version (`v34.0.0`), minor updates (`v34.0.1`) and major updates (`v34.1.0`).

### Release Tags

Every release, that is, a version that is pushed to the App Store, has a _Release Tag_. The release tag follows [semantic versioning] similar to what we do for [Fenix](https://github.com/mozilla-mobile/fenix).

Examples of semantic versioning are:

 - `v34.0.0` for the first major 34 release
 - `v34.0.0-rc.2` for the second Release Candidate for the 34 release
 - `v34.0.3` for the third minor update for the 34 release

It is explained below in the release checklist when to use what tags.

Release Tags are related to GitHub Releases. In fact, right no wwe do not create tags manually through Git. Instead we create a [GitHub Release]() for Focus.

Examples of past releases:

 - [v34.0.0-rc.5](https://github.com/mozilla-mobile/focus-ios/releases/tag/v34.0.0-rc.5) - A release candidate
 - [v34.0.0](https://github.com/mozilla-mobile/focus-ios/releases/tag/v34.0.0) - The final release of Focus 34

Right now releases are created manually through the GitHub Releases UI. We try to give the releases consistent versioning, names and descriptions. The above v34 release is a good example.

## Release Process

### New Major Release Checklist

1. [Bump the version number update build numbers](https://github.com/mozilla-mobile/focus-ios/commit/b4dc4b32665070ab2a54efbcf32265469f7c0cfb)
2. [Import localization from l10n](https://github.com/mozilla-mobile/focus-ios/wiki/Importing-Locales)
3. Make sure link for "what's new" SUMO article is ready
    > It should live at: whats-new-focus-ios-MAJOR_VERSION_NUMBER (e.g. whats-new-focus-ios-7). The full string can be found [here](https://github.com/mozilla-mobile/focus-ios/blob/917f0bb61fd66cba26d33f0cc447acc00c0bfb62/Blockzilla/SupportUtils.swift#L18) where 'escaped topic' is the aforementioned string.
4. [Create a new GitHub release](https://github.com/mozilla-mobile/focus-ios/releases)
5. Upload the master build for Focus and Klar to iTunes Connect from the BuddyBuild Dashboard
