+++
author = "Thomas Evensen"
title = "New tasks"
date = "2025-02-11"
tags = ["new tasks","profile"]
categories = ["synchronize"]
+++

A task needs at least a source folder and a destination folder. The destination can be a local attached disk or a remote server.

<div class="alert alert-danger" role="alert">

Always verify the result of a new task before executing. Use the **Verify** tab in the task inspector; see [Verify a task](/docs/shortcuts/verify-and-allow/).

</div>

In **Tasks**, click **Add Task** in the toolbar. The *Add Task* sheet opens. Fill in the fields and click **Add**; **Add** stays disabled until the required fields are filled in. Tasks are saved automatically.

{{< figure src="/images/ui/add-task.webp" alt="The Add Task sheet" position="center" style="border-radius: 8px;" >}}

### Task fields

##### Task type

- *Synchronize* - the default: copies data from a *source* to a *destination*
- *Snapshot* - like synchronize, but keeps earlier versions of changed and deleted files; see [Snapshots](/docs/core-features/snapshots/)
- *Remote pull* - copies data from a remote server to a *local* folder
    - enter the *local* folder as *Source* and the *remote* folder as *Destination*; RsyncUI reverses the direction when it runs the task

##### Synchronize ID

- *Synchronize ID* - a name for the task, shown in lists

##### Source and Destination

- *Source folder* - required; type the path or click the folder button to choose it
- *Destination folder* - required; type the path or click the folder button to choose it

##### Trailing Slash on Source folder

A trailing `/` on the *source* changes what rsync copies:

- *on* (`source/`, recommended) - copies the **contents** of the source directory into the destination
- *off* (`source`) - copies the source directory **itself**, including its name, into the destination, creating `destination/source/...`

A trailing slash on the destination has no effect.

##### Remote

- *Remote user* - username for login to the remote server
- *Remote server* - either server name or IP address for the remote server

Leave both empty when the destination is a local attached disk.

### Delete Tasks

Select the tasks to delete and choose Delete from the Edit menu, or press the `Delete` key. RsyncUI asks you to confirm before the tasks are deleted.

{{< figure src="/images/ui/delete-task.webp" alt="Confirm deleting a task" position="center" style="border-radius: 8px;" >}}

### Copy and Paste Tasks

Copy and paste tasks with `⌘C` and `⌘V`, or from the Edit menu. Pasting creates copies of the selected tasks with all their parameters, marked as "copy".
