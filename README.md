# Origami's F-Droid repository

An [F-Droid](https://f-droid.org) repository for the [Origami](https://github.com/jamesbraid/origami)
Android app. The repository holds signed release APKs only; Origami's release workflow
adds each full release (not release candidates) and signs the index. Nothing is built here.

## Add it to F-Droid

In F-Droid, open Settings, Repositories, then add a repository with this address:

    https://jamesbraid.github.io/fdroid-origami/repo

Enter this fingerprint, the SHA-256 of the key that signs the index, when asked:

    2EE4D65E43A8D2E5A0A0A67AD55EC603CB8A7FD705ECFE9A439A110B8A6191D8

Or open this link on the phone, which carries both:

    https://jamesbraid.github.io/fdroid-origami/repo?fingerprint=2EE4D65E43A8D2E5A0A0A67AD55EC603CB8A7FD705ECFE9A439A110B8A6191D8

The index key is separate from the key that signs the APK. The APK carries the same
signature as the one on [the release page](https://github.com/jamesbraid/origami/releases),
so F-Droid updates an APK installed from there, and the other way round.

## Layout

- `config.yml`: the repository's name and address. The index key's password and the
  keystore are not in it; the release workflow supplies them.
- `metadata/fans.irix.origami.yml`: the app's description and links. `config/` names the
  category and anti-feature it uses.
- `repo/`: the signed index (`index-v1.jar`, `entry.jar`, `index-v2.json`) and the APKs.
  It is written by the release workflow, not by hand.

The site is served by GitHub Pages from the root of `main`.
