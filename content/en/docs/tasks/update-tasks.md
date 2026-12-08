+++
author = "Thomas Evensen"
title =  "Update tasks"
linkTitle = "Update tasks and the inspector"
date = "2026-12-08"
tags = ["update","profile"]
categories = ["synchronize"]
+++

In **Tasks**, selecting a task opens the task inspector on the right. The inspector has four tabs: **General**, **Rsync Options**, **Logs** and **Verify**. Make your changes in the relevant tab, then click **Save** to write them to storage.

<div class="alert alert-danger" role="alert">

After changing any task parameter, always verify the task with a `--dry-run` before executing it. Use the **Verify** tab in the task inspector; see [Verify a task](/docs/shortcuts/verify-and-allow/).

</div>

### General

{{< figure src="/images/ui/inspector-general.png" alt="Task inspector, General tab" position="center" style="border-radius: 8px;" >}}

The **General** tab holds the Synchronize ID, the trailing slash on the source folder, the source and destination folders, the remote user and server, and the button for the RsyncUI Widget URL (see [URL commands](/docs/advanced/url-commands/)). New tasks are created with **Add Task** in the toolbar.

### Rsync Options

{{< figure src="/images/ui/inspector-rsync-options.png" alt="Task inspector, Rsync Options tab" position="center" style="border-radius: 8px;" >}}

The **Rsync Options** tab lists additional rsync arguments (here exclude rules), the SSH connection settings and the *Destination behavior*. When **Delete destination items missing from the source** (`--delete`) is on, a red warning says that synchronization may remove files from the destination. See [Parameters to rsync](/docs/core-features/parameters/).

### Logs

{{< figure src="/images/ui/inspector-logs.png" alt="Task inspector, Logs tab" position="center" style="border-radius: 8px;" >}}

The **Logs** tab shows the run history of the selected task: date, number of files, size and time used. The footer shows the number of log records for the task.

### Verify

The **Verify** tab shows the exact rsync command for the task and runs a dry run of it. It is also where a task is allowed in Shortcuts. See [Verify a task](/docs/shortcuts/verify-and-allow/).

### Halting and releasing tasks

In **Synchronize**, right-click a task and choose **Toggle halt task** to temporarily disable it. A halted task is excluded from estimates and execution. Choose **Toggle halt task** again to restore it; the task resumes with its original type. See [Pause a task](/docs/getting-started/important/#pause-a-task).
