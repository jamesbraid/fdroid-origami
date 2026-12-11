# Origami's F-Droid repository settings

The settings and app description for the [F-Droid](https://f-droid.org) repository of the
[Origami](https://github.com/jamesbraid/origami) Android app. This repository holds no APK and
no index. Origami's release workflow rebuilds the repository on each full release (not release
candidates) from the APKs of the newest three releases, signs the index and publishes it with
GitHub Pages. Nothing is built or served from here.

## Add it to F-Droid

In F-Droid, open Settings, Repositories, then add a repository with this address:

    https://jamesbraid.github.io/origami/fdroid/repo

Enter this fingerprint, the SHA-256 of the key that signs the index, when asked:

    2EE4D65E43A8D2E5A0A0A67AD55EC603CB8A7FD705ECFE9A439A110B8A6191D8

Or open this link on the phone, which carries both:

    https://jamesbraid.github.io/origami/fdroid/repo?fingerprint=2EE4D65E43A8D2E5A0A0A67AD55EC603CB8A7FD705ECFE9A439A110B8A6191D8

The index key is separate from the key that signs the APK. The APK carries the same
signature as the one on [the release page](https://github.com/jamesbraid/origami/releases),
so F-Droid updates an APK installed from there, and the other way round.

The repository address is inside the signed index, so it cannot change without everyone
adding the repository again.

## What is here

- `config.yml`: the repository's name and address. The index key's password and the
  keystore are not in it; the release workflow supplies them for one run.
- `metadata/fans.irix.origami.yml`: the app's description and links.
- `config/`: the category and anti-feature the metadata uses.
