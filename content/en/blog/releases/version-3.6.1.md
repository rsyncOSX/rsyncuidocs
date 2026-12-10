+++
author = "Thomas Evensen"
title = "Version 3.6.1"
date = "2026-12-10"
tags = ["changelog","version 3.6.1"]
categories = ["changelog"]
+++

# RsyncUI 3.6.1

<div class="alert alert-warning" role="alert">

**Version 3.6.1 is in development.** There is no build yet. This page lists the changes so far and will be updated until the release.

</div>

In the documentation, see [Log settings](/docs/settings/log-settings/).

## What is new

- **Continue if a volume is not mounted.** A new setting in *Log settings*, off by default. If a task uses a local disk under `/Volumes` that is not mounted, estimate and synchronize skip that task and continue with the rest, instead of stopping. rsync still finds the problem: the task is only skipped when rsync fails and the volume is missing. Any other error stops the run as before.
  - Skipped tasks are not synchronized, get no log record, and keep their last run date.
  - When the run is done, one message lists the tasks that were not synchronized and the volume each one needs.
  - Only local paths are checked: the source, and the destination of local tasks. Remote tasks are not affected.
  - The *Estimate Tasks* and *Synchronize Tasks* Shortcuts actions are not affected, and still stop when a source is missing.
