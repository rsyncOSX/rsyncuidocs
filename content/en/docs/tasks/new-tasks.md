+++
author = "Thomas Evensen"
title = "New tasks"
date = "2025-02-11"
tags = ["new tasks","profile"]
categories = ["synchronize"]
+++

A task needs at least a source folder and a destination folder. The destination can be a local attached disk or a remote server.

<div class="alert alert-danger" role="alert">

Always verify the result of a new task before executing. Use the **Verify** tab in the task inspector; see [Verify a task](/docs/tasks/verify-task/).

</div>

In **Tasks**, click **Add Task** in the toolbar. While you create or edit a task, RsyncUI summarises the task direction and its source and destination.

Press `Return` to move to the next field. Pressing `Return` in the last field adds the task. Tasks are saved automatically.

{{< figure src="/images/add/add.png" alt="" position="center" style="border-radius: 8px;" >}}

### Delete Tasks

Select the tasks to delete and choose Delete from the Edit menu, or press the `Delete` key.

{{< figure src="/images/add/delete.png" alt="" position="center" style="border-radius: 8px;" >}}

### Task fields

##### Action

- *synchronize* - the default: copies data from a *source* to a *destination*
- *snapshot* - like synchronize, but keeps earlier versions of changed and deleted files
- *syncremote* - copies data from a remote server to a *local* folder
    - enter the *local* folder as *Source* and the *remote* folder as *Destination*; RsyncUI reverses the direction when it runs the task

##### Folder Parameters

- *Source folder* - required field
- *Destination folder* - required field

##### Trailing /

A trailing `/` on the *source* changes what rsync copies:

- *source with trailing slash* (`source/`) - copies the **contents** of the source directory into the destination
- *source without trailing slash* (`source`) - copies the source directory **itself**, including its name, into the destination, creating `destination/source/...`

A trailing slash on the destination has no effect.

- *Add* (recommended) - add a trailing slash to both the source and destination, so the folder's contents are copied
- *Do not add* - do not add a trailing slash, or if added remove it
- *Do not check* - leave the source and destination exactly as typed

##### Synchronize ID

- *Synchronize ID* - a name for the task, shown in lists

##### Remote Parameters

- *Remote username* -  username for login to the remote server
- *Remote server* - either server name or IP address for the remote server

### Copy and Paste Tasks

Copy and paste tasks with `⌘C` and `⌘V`, or from the Edit menu. Pasting creates copies of the selected tasks with all their parameters, marked as "copy".
