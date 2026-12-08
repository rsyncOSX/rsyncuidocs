+++
author = "Thomas Evensen"
title = "Shortcuts, Siri and Spotlight"
linkTitle = "Shortcuts"
date = "2026-12-08"
weight = 16
description = "Run RsyncUI tasks from the Shortcuts app, Siri and Spotlight. New in version 3.6.0."
tags = ["shortcuts","siri","spotlight","version 3.6.0"]
categories = ["shortcuts"]
+++

<div class="alert alert-info" role="alert">

**New in version 3.6.0.** RsyncUI can now estimate and synchronize from the Shortcuts app, Siri and Spotlight, without opening the RsyncUI window.

</div>

RsyncUI adds two actions to the Shortcuts app. They also work from Siri and Spotlight, without opening the RsyncUI window, and RsyncUI quits by itself when the action is done.

| Action | What it does |
| --- | --- |
| **Estimate Tasks** | A dry run of a profile, or of selected tasks. Reports files to transfer, size and files to delete. Changes nothing, and works for every task. |
| **Synchronize Tasks** | Estimates first, then synchronizes the tasks that have changes, following each task's own `--delete` setting. Writes log records like a run in RsyncUI. |

*Synchronize Tasks* only runs tasks that are verified and allowed in Shortcuts; see [Verify and allow a task](/docs/shortcuts/verify-and-allow/). Before synchronizing, it also stops when:

- the source folder of a task with `--delete` is missing or empty, for example a disconnected drive
- **Confirm execute** is turned on in Settings and the estimate needs confirmation
- the estimate shows more deletions than the optional **Maximum Deletions** in the shortcut
- RsyncUI is already running a task

The actions, messages and Siri phrases are available in English, Simplified Chinese and Traditional Chinese. Example Siri phrases: *"Estimate Documents in RsyncUI"* and *"Synchronize Documents with RsyncUI"*, where *Documents* is a profile name.

### Step by step

1. [Verify and allow a task](/docs/shortcuts/verify-and-allow/): verify each task in RsyncUI and allow it in Shortcuts.
2. [Create a shortcut](/docs/shortcuts/create-shortcut/): add the RsyncUI action in the Shortcuts app and run it.
3. [After a shortcut run](/docs/shortcuts/after-the-run/): check the result and the log record in RsyncUI.
4. [Troubleshooting](/docs/shortcuts/troubleshooting/): if a shortcut shows *Unknown Action*.
