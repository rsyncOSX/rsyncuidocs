+++
author = "Thomas Evensen"
title =  "Synchronize data"
date = "2026-12-08"
tags = ["synchronize"]
categories = ["synchronize"]
+++

<div class="alert alert-secondary" role="alert">

The *Synchronize* workspace estimates and runs all or selected tasks in a single operation. Estimate first: an estimate is a `--dry-run` that shows what will change, without changing any files.

</div>

### The Synchronize workspace

{{< figure src="/images/ui/synchronize.png" alt="Synchronize workspace" position="center" style="border-radius: 8px;" >}}

RsyncUI opens in **Synchronize**. The sidebar holds the profile picker, *Actions* (Synchronize, Tasks) and *Tools* (Restore, Profiles), with the rsync version at the bottom. The task table shows each task with its source, destination (server and path) and when it last ran.

- The run bar at the bottom has **Estimate (Dry Run)** and **Synchronize**. With no task selected, they act on all enabled tasks; select one or more tasks to act on those only.
- The toolbar has **Estimate & Sync**, which estimates and then synchronizes the tasks with changes, **Reset**, and a filter by Synchronize ID.
- Select a task to see a summary below the table: its source and destination, with the remote user and server.
- The synchronization progress is shown below the task table.
- Right-click a task to halt it (**Toggle halt task**); see [Pause a task](/docs/getting-started/important/#pause-a-task).

### Estimate (Dry Run)

{{< figure src="/images/ui/estimate.png" alt="Estimate result" position="center" style="border-radius: 8px;" >}}

The result of an estimate. Summary cards at the top show files **Created**, **Transferred**, **Deleted** and the **Transfer size** for all tasks. The table shows the numbers per task; tasks with changes are highlighted in blue. Here only *GitHub backup* has changes. Click **Synchronize** to run the estimated tasks.

### Safer runs

- The run confirmation shows where data goes and which deletion options are in effect.
- A warning is shown when deletion (`--delete`) is enabled for a task.
- If a dry run cannot determine the changes, you must confirm before the task runs.
- After an incomplete preview, only the tasks that were estimated are synchronized.

### After the run

When the run is done, a log record is added to each task. Open the **Logs** tab in the [task inspector](/docs/tasks/update-tasks/#logs) to see the run history.
