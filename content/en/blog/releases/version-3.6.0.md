+++
author = "Thomas Evensen"
title = "Version 3.6.0"
date = "2026-12-02"
tags = ["changelog","version 3.6.0","shortcuts"]
categories = ["changelog"]
+++

# RsyncUI 3.6.0

<div class="alert alert-info" role="alert">

**Version 3.6.0 is planned as the next official release by mid December 2026.** It is available now as a test release from [GitHub](https://github.com/rsyncOSX/RsyncUI/releases/tag/v3.6.0).

If no issues are found during testing, there will be no new builds: the current build (`219`) will only change status from test release to released. Please report problems in the [RsyncUI issues](https://github.com/rsyncOSX/RsyncUI/issues).

</div>

In the documentation, see [Synchronize data](/docs/core-features/synchronize/), [Update tasks and the inspector](/docs/tasks/update-tasks/), [Verify a task](/docs/tasks/verify-task/) and [Shortcuts, Siri and Spotlight](/docs/advanced/shortcuts/) for the new interface.

## What is new

- **A redesigned interface.** The Synchronize and Tasks workspaces are rebuilt around the task table, with a persistent preview and run bar. Restore, Snapshots and Profiles follow the same layout.
- **A task inspector** for the selected task, with *General*, *Rsync Options*, *Logs* and *Verify* tabs.
- **Safer runs.** The run confirmation shows where data goes and which deletion options are in effect, with a warning when `--delete` is enabled.
- **Shortcuts, Siri and Spotlight.** The new *Estimate Tasks* and *Synchronize Tasks* actions run profiles or selected tasks without opening the RsyncUI window. Tasks must be verified and allowed in RsyncUI before *Synchronize Tasks* runs them.
- **Languages.** Traditional Chinese is new, and Simplified Chinese is updated for the new interface.

## Before you test

- **Back up your settings.** RsyncUI keeps its tasks, logs and settings in `~/.rsyncosx`. Copy that folder first:
  ```bash
  cp -R ~/.rsyncosx ~/rsyncosx-backup
  ```
- **Going back to 3.5.0.** Version 3.5.0 ignores the Shortcuts approvals and drops them if it saves the tasks, so they must be allowed again in 3.6.0. If anything else looks wrong after going back, restore your backup.
- **Homebrew installs the stable version.** To test 3.6.0, download it from the [GitHub release](https://github.com/rsyncOSX/RsyncUI/releases/tag/v3.6.0).
