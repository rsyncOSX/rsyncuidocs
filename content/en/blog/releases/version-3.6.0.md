+++
author = "Thomas Evensen"
title = "Version 3.6.0"
date = "2026-12-02"
tags = ["changelog","version 3.6.0","shortcuts"]
categories = ["changelog"]
+++

# RsyncUI 3.6.0

<div class="alert alert-info" role="alert">

**Version 3.6.0 is released.** No issues were reported during the test period, so there is no new build: the test build (`219`) is now the official release. Download it from [GitHub](https://github.com/rsyncOSX/RsyncUI/releases/tag/v3.6.0) or install it with Homebrew.

</div>

In the documentation, see [Synchronize data](/docs/core-features/synchronize/), [Update tasks and the inspector](/docs/tasks/update-tasks/), [Verify a task](/docs/tasks/verify-task/) and [Shortcuts, Siri and Spotlight](/docs/advanced/shortcuts/) for the new interface.

## What is new

- **A redesigned interface.** The Synchronize and Tasks workspaces are rebuilt around the task table, with a persistent preview and run bar. Restore, Snapshots and Profiles follow the same layout.
- **A task inspector** for the selected task, with *General*, *Rsync Options*, *Logs* and *Verify* tabs.
- **Safer runs.** The run confirmation shows where data goes and which deletion options are in effect, with a warning when `--delete` is enabled.
- **Shortcuts, Siri and Spotlight.** The new *Estimate Tasks* and *Synchronize Tasks* actions run profiles or selected tasks without opening the RsyncUI window. Tasks must be verified and allowed in RsyncUI before *Synchronize Tasks* runs them.
- **Languages.** Traditional Chinese is new, and Simplified Chinese is updated for the new interface.
