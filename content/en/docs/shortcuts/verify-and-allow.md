+++
author = "Thomas Evensen"
title = "Verify and allow a task"
linkTitle = "1. Verify and allow"
date = "2026-12-08"
weight = 10
description = "Verify a task and allow it to be synchronized from Shortcuts."
tags = ["verify","shortcuts","version 3.6.0"]
categories = ["shortcuts"]
+++

Always verify a new or changed task before you run it. Verifying runs rsync with `--dry-run`: rsync reports what it would copy or delete, without changing any files.

1. In **Tasks**, select the task and open the **Verify** tab in the task inspector.
2. Choose **Verify Task** in the toolbar and check the result.
3. To let the *Synchronize Tasks* shortcut run the task, click **Not allowed in Shortcuts** in the toolbar. It turns into a green **Allowed in Shortcuts**, and the task gets a green checkmark in the task list.

### The Verify tab

{{< figure src="/images/ui/inspector-verify.png" alt="Task inspector, Verify tab" position="center" style="border-radius: 8px;" >}}

The **Verify** tab shows the exact rsync command for the selected action, and other commands such as *List Remote Files*, each with a copy button. The toolbar has **Verify Task** and the **Not allowed in Shortcuts** toggle.

### Verify Task

{{< figure src="/images/ui/verify-result.png" alt="Result of Verify Task" position="center" style="border-radius: 8px;" >}}

**Verify Task** runs a dry run of the task and shows the result: totals for files, catalogs and bytes, a summary of new, deleted and changed files, and the rsync output.

### Allow the task in Shortcuts

*Synchronize Tasks* in [Shortcuts, Siri and Spotlight](/docs/shortcuts/) only runs tasks you have approved. After checking the result of **Verify Task**, click **Not allowed in Shortcuts** to allow the task. The toolbar now shows a green **Allowed in Shortcuts**, the task gets a checkmark in the task list, and clicking the toggle again removes the approval.

Changing what the task does (source, destination, server, user, rsync or SSH options) removes the approval, so the task must be verified again. Renaming the task does not.

Next: [Create a shortcut](/docs/shortcuts/create-shortcut/).
