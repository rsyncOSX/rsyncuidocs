+++
author = "Thomas Evensen"
title = "Create and run a shortcut"
linkTitle = "2. Create a shortcut"
date = "2026-12-08"
weight = 20
description = "Create a Synchronize Tasks shortcut in the Shortcuts app and run it."
tags = ["shortcuts","siri","spotlight","version 3.6.0"]
categories = ["shortcuts"]
+++

### Shortcuts on the Dock

Shortcuts can be added to the Dock for quick access. Here, both RsyncUI shortcuts for the Default profile are on the Dock.

{{< figure src="/images/ui/shortcuts-dock.png" alt="RsyncUI Shortcuts on the Dock" position="center" style="border-radius: 8px;" >}}

### RsyncUI actions in Shortcuts

{{< figure src="/images/ui/shortcuts-actions.png" alt="RsyncUI actions in the Shortcuts app" position="center" style="border-radius: 8px;" >}}

In the Shortcuts app, search for *rsyncui* to find the two RsyncUI actions: **Estimate Tasks** and **Synchronize Tasks**.

### Create a Synchronize Tasks shortcut

{{< figure src="/images/ui/shortcuts-synchronize-action.png" alt="Synchronize Tasks action" position="center" style="border-radius: 8px;" >}}

Adding **Synchronize Tasks** creates the action *Synchronize Tasks in Default*. Choose the profile, and optionally the tasks (leave empty for all tasks in the profile). The expand arrow shows more options, such as **Maximum Deletions**.

### The shortcut in the library

{{< figure src="/images/ui/shortcuts-library.png" alt="Shortcut in the Shortcuts library" position="center" style="border-radius: 8px;" >}}

The new shortcut appears under *All Shortcuts* and can be run from the Shortcuts app, Siri or Spotlight.

### Tasks not allowed

{{< figure src="/images/ui/shortcuts-not-allowed.png" alt="Not allowed in Shortcuts message" position="center" style="border-radius: 8px;" >}}

Running the shortcut while only *GitHub backup* is allowed stops with a message listing the tasks that are not allowed (*GitDocuments* and *DXO Database V9*), asking you to [verify them in RsyncUI and allow them in Shortcuts](/docs/shortcuts/verify-and-allow/).

### All tasks allowed

{{< figure src="/images/ui/shortcuts-all-allowed.png" alt="All tasks allowed" position="center" style="border-radius: 8px;" >}}

After verifying and allowing the remaining tasks, every task in the list has a green checkmark. With no task selected, the inspector says *Select a task*.
