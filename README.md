# Flutter UI Challenge — SMART Washing Machine (Forked)

![Flutter smart washing machine app](https://github.com/pawlik92/flutter_whirlpool/raw/master/doc/img/main.png)

This repository is a fork of the original project by `pawlik92` and the UI concept by `Dimest`.

**Maintained and modified by:** Syed Mohamed Afsal (GitHub: `syedmohamedafsal`)

## Original project

The application was implemented based on this UI concept: https://dribbble.com/shots/11018635-Washing-machine

Original author and concept credit: **Dimest** — see https://dribbble.com/Dimest

Fork source: https://github.com/pawlik92/flutter_whirlpool

If you want to be informed about new projects, follow me on [Instagram](https://www.instagram.com/syedmd_afsal)

## This fork — purpose & identity

I forked and am maintaining this project to customize, extend, and prepare it for further development and distribution. Below you will find exact changes made in this fork, the tools and environment used, and step-by-step instructions to reproduce the build and development workflow.

## What I have done (inch-by-inch)

- Forked the original repository and created a `master` branch from `main` to host my working snapshot.
- Committed pending workspace changes (for example, platform-specific updates under `ios/`).
- Updated this `README.md` to include identity, detailed changelog and build/run instructions.
- Preserved original credits to the UI concept author and the original project owner while clearly marking this repository as a fork and maintained by me.

If you need a more granular commit-by-commit log, run `git log --oneline --decorate --graph` locally.

## Files/areas touched in this session

- `README.md` — updated to add fork/maintainer information and detailed notes.
- Git: created and pushed branch `master` tracking `origin/master` with the working snapshot.

## Tools and technologies used

- Flutter (3.0+ recommended)
- Dart SDK (compatible with the Flutter version)
- Box2D (used by the project for the balls simulation)
- Android SDK / Android Studio (for Android builds)
- Xcode (for iOS builds on macOS)
- Git (for source control)

## How to build and run (step-by-step)

1. Install Flutter: https://flutter.dev/docs/get-started/install (recommended 3.0+).
2. From the project root run:

```bash
flutter pub get
flutter run            # selects a connected device automatically
flutter run -d chrome  # run on web (if web enabled)
```

3. To run on iOS (macOS):

```bash
cd ios
pod install
open Runner.xcworkspace
# then build/run from Xcode or use `flutter run -d <device>` from project root
```

4. To build release APK / IPA, follow standard Flutter release guides:

https://flutter.dev/docs/deployment/android
https://flutter.dev/docs/deployment/ios

## Reproducible commands I ran during maintenance

```bash
# example sequence used when updating this fork
git checkout main
git checkout -b master
git add -A
git commit -m "Save current work on master branch"
git push -u origin master
```

## Notes on contributions and attribution

This fork contains work by the original project author and UI designer. I respect the original project's license and attribution; this README updates are to document maintenance and identity for collaborators and users.

If you want me to include a specific display name, email, or a different GitHub profile URL, tell me and I'll update the README accordingly.

## Tips

In settings, you can switch to dark mode and turn off "metaball effect".

![How to disable metaball](https://github.com/pawlik92/flutter_whirlpool/raw/master/doc/img/settings.png)

# washing_machine
