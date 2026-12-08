+++
author = "Thomas Evensen"
title = "Important"
date = "2025-03-22"
weight = 10
tags = ["important"]
categories = ["general information"]
+++

Before using RsyncUI, review these key notes.

The interface may feel challenging if you are new to the `rsync` command-line tool. RsyncUI focuses on making `rsync` easier to use, not on teaching every `rsync` concept.

<div class="alert alert-secondary" role="alert">

With the built-in `/usr/bin/rsync` (openrsync), the progress bar may not update during synchronization. Installing rsync 3.x fixes this; see [Latest version of rsync](/docs/getting-started/rsync-version/).

</div>

### Not a backup tool for everyone

RsyncUI specializes in synchronization and file management. The command-line tool rsync performs the actual work. If you need a full system backup tool that creates complete disk images, RsyncUI is not the right fit.

### Delete parameter 

The `--delete` parameter keeps the destination in exact sync with the source. When a file is removed from the source, rsync removes it from the destination. With `--delete` disabled, the destination will accumulate files removed from the source.

Know whether `--delete` is on or off before you run; it controls whether the destination mirrors the source.

<div class="alert alert-danger" role="alert">
  
As a safety precaution, `--delete` is *not* enabled by default on new tasks. Turn it on if you need the destination to mirror the source.

</div>

#### Add and remove the delete parameter

In **Tasks**, select the task, open the **Rsync Options** tab in the task inspector, and toggle **Delete destination items missing from the source** under *Destination behavior* (**ON** means included). When it is on, a red warning says that synchronization may remove files from the destination. After toggling, click **Save**.

- if ON, the --delete parameter is included
- if OFF, the --delete parameter is removed

{{< figure src="/images/ui/inspector-rsync-options.png" alt="" position="center" style="border-radius: 8px;" >}}

### Always verify new task

Before running a new task, verify it with a dry run (`--dry-run`) and inspect the result. If you set an empty source and `--delete` is enabled, rsync will delete all files in the destination.

<div class="alert alert-danger" role="alert">

Incorrect rsync parameters can delete data, and RsyncUI does not block such choices. See [Your first task](/docs/getting-started/getting-started/#verify-your-task) for how to verify a task before running it.

</div>

### Pause a task

You can pause (halt) a task so it is skipped. In **Synchronize**, right-click a task and choose **Toggle halt task**; choose it again to resume the task. The task keeps its type when resumed. Halted tasks are greyed out.

{{< figure src="/images/ui/halt-task.webp" alt="Toggle halt task in the context menu" position="center" style="border-radius: 8px;" >}}

### Keep copies of changed or deleted files

By default, a synchronization overwrites changed files and (with `--delete`) removes deleted ones in the destination. To keep the previous versions, use one of these options.

<div class="alert alert-secondary" role="alert">

**Option 1:** `rsync` supports a *backup* flag. Switching **Backup replaced files** *on* in the task's **Rsync Options** tab adds the required parameters. You can change the backup directory to any location.  

**Option 2:** *Snapshots* keep a full history of earlier versions and require rsync 3.x. See [Snapshots](/docs/core-features/snapshots/).

</div>
