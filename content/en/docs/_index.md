---
title: RsyncUI - a GUI for rsync
linkTitle: Documentation
menu: { main: { weight: 20 } }
---

*RsyncUI* is a macOS app for synchronizing files, built with Swift and SwiftUI for macOS Sonoma and later. RsyncUI provides the interface; the command-line tool rsync does the actual synchronization.

<div class="alert alert-info" role="alert">

**New in version 3.6.0: Shortcuts, Siri and Spotlight.** Estimate and synchronize your tasks from the Shortcuts app, Siri or Spotlight, without opening the RsyncUI window. Tasks must be verified and allowed in RsyncUI first. See [Shortcuts, Siri and Spotlight](/docs/shortcuts/).

</div>

RsyncUI is free and open source under the [MIT license](/docs/reference/license/), and will stay that way.

### Start here

1. [Install RsyncUI](#installation)
2. Read [Important](/docs/getting-started/important/): what to know before your first sync
3. [Install the latest rsync](/docs/getting-started/rsync-version/) (version 3.x)
4. [Create your first task](/docs/getting-started/getting-started/) and verify it with a dry run
5. Syncing to a server? Set up [SSH keys](/docs/ssh-setup/ssh-keys/)

### Installation

Install with Homebrew:
```bash
brew install --cask rsyncui
```

or download the latest release from [GitHub](https://github.com/rsyncOSX/RsyncUI/releases/). RsyncUI is a Universal macOS Binary and runs natively on Apple Silicon and Intel Macs.

Homebrew verifies the SHA-256 hash automatically. If you download from GitHub, check the hash yourself and compare it with the one on the release page (use the file name you downloaded):
```bash
shasum -a 256 ~/Downloads/RsyncUI.3.6.0.dmg
```

See the [release notes](/blog/releases/) for what is new in each version.

<div class="alert alert-secondary" role="alert">

RsyncUI is *digitally signed* and *notarized* by Apple to protect against tampering. It is not sandboxed: sandboxing would block access to hidden directories such as `.ssh` or `.rsyncosx` and prevent using Homebrew's rsync, making RsyncUI ineffective.

</div>

### Privacy statement

RsyncUI is a desktop-only app with no server component. It does not send logs off your Mac. Task data and logs stay local; you can back them up to your Documents directory from Settings. Data leaves your Mac only when you enable tasks that target a remote server, and you are responsible for securing that data.
