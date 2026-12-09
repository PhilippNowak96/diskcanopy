# DiskCanopy

**See what fills your Mac's disk – and what can safely go.**

DiskCanopy is a free disk space analyzer for macOS. It maps every folder as a treemap, explains the folders you don't recognize, and helps you clean up without guessing.

**[Download for Mac](https://philippnowak96.github.io/diskcanopy/downloads/DiskCanopy.dmg)** · macOS 15 or later · Apple silicon and Intel · [Website](https://philippnowak96.github.io/diskcanopy/) · [Folder Guide](https://philippnowak96.github.io/diskcanopy/folders.html)

- **The whole disk at a glance**: every rectangle is a file, sized by the space it takes. Click in the map or the folder list, zoom into any folder, color by file type, Quick Look anything.
- **Knows what folders are**: explains more than 130 folders that macOS, apps and developer tools create, and whether they come back by themselves.
- **Recommendations you can check**: old device backups, leftovers of old app versions, caches and build data of forgotten projects, each with the reason and the exact folders.
- **Careful cleanup**: collect items, review them, then move them to the Trash. Only caches and logs may be deleted at once, and every action is logged.
- **Private**: no account, no analytics, no uploads. The only network request is the optional check for updates.

## About this repository

This repository hosts the website, the downloads and the update feed (served by GitHub Pages). The app's source code is not public. The knowledge base it uses to explain folders is open: [diskcanopy-rules](https://github.com/PhilippNowak96/diskcanopy-rules).

| Path | What it is |
|---|---|
| `index.html`, `folders.html` … | The website |
| `downloads/` | Every released DMG; `DiskCanopy.dmg` is always the newest |
| `appcast.xml` | The update feed the app checks (Sparkle) |

The files are published from the app's release tooling, so pull requests to the website can't be merged directly. Corrections are still welcome as issues.

## Feedback and contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short:

- **Bugs and ideas for the app**: [open an issue](https://github.com/PhilippNowak96/diskcanopy/issues/new/choose).
- **A folder DiskCanopy doesn't know, or explains wrongly**: that goes to [diskcanopy-rules](https://github.com/PhilippNowak96/diskcanopy-rules), where you can open an issue or a pull request.
- **Support the project**: [buy me a coffee](https://philippnowak96.github.io/diskcanopy/coffee.html).

## Privacy and legal

[Privacy Policy](https://philippnowak96.github.io/diskcanopy/privacy.html) · [Datenschutzerklärung](https://philippnowak96.github.io/diskcanopy/datenschutz.html) · [Legal notice](https://philippnowak96.github.io/diskcanopy/legal.html)

DiskCanopy is free to download and use. The app itself is not open source; the [folder rules](https://github.com/PhilippNowak96/diskcanopy-rules) are MIT-licensed.
