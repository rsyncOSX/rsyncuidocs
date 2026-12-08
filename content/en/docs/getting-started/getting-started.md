+++
author = "Thomas Evensen"
title = "Your first task"
linkTitle = "Your first task"
date = "2025-02-12"
weight = 20
tags = ["getting started"]
categories = ["general information"]
+++

New to RsyncUI? Read [Important](/docs/getting-started/important/) first, then [Latest version of rsync](/docs/getting-started/rsync-version/), then come back here to create and verify your first task.

### Where can RsyncUI synchronize to?

- **A local attached disk.** Connect the disk, then add a *source* and a *destination*, and you are ready to run your first task. See [New tasks](/docs/tasks/new-tasks/).
- **A remote server**, on the internet or your local network. This requires *passwordless login with SSH keys*; password login is not supported. Once your keys are set up (see [SSH keys and passwordless login](/docs/ssh-setup/ssh-keys/)), add a *source*, *destination*, *login id* and *server name*.

### Verify your task

<div class="alert alert-danger" role="alert">

*Always* verify a new or changed task. After adding or editing a task, or after changing rsync parameters, verify it in the **Verify** tab of the task inspector.

</div>

In **Tasks**, select the task, open the **Verify** tab and choose **Verify Task** in the toolbar. This runs rsync with `--dry-run`: rsync reports what it would copy or delete, without changing any files. See [Verify a task](/docs/shortcuts/verify-and-allow/).

{{< figure src="/images/ui/verify-result.png" alt="Result of Verify Task" position="center" style="border-radius: 8px;" >}}

### Stopping a running task

RsyncUI runs the command-line tool `rsync` and monitors its progress until it finishes.

You can abort a task at any time. Wait until the abort and cleanup have finished before you start another task; otherwise the app may become unresponsive.

### The sidebar

The sidebar holds the profile picker, *Actions* (Synchronize, Tasks) and *Tools* (Restore, Profiles). Two Sidebar options appear only when at least one task needs them:

- *Snapshot*: for *snapshot* tasks
	- requires rsync 3.x
- *Restore*: for *synchronize* and *snapshot* tasks whose *destination* is on a *remote server*
	- with openrsync, only for synchronize tasks

<div class="alert alert-secondary" role="alert">

If the Sidebar is hidden, click the Hide Sidebar icon (top left) or turn off *Hide the Sidebar on startup* in Settings.

</div>

### Showing hidden actions

Some actions are hidden by default to keep the menus uncluttered. Press `⌘S`, or use the Task main menu, to show or hide Charts, Quick task, the log view and other options. The primary Sidebar menu also changes depending on your tasks.
