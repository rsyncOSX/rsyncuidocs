+++
author = "Thomas Evensen"
title = "After a shortcut run"
linkTitle = "3. After the run"
date = "2026-12-08"
weight = 30
description = "Check the result and the log record of a shortcut run in RsyncUI."
tags = ["shortcuts","siri","spotlight","version 3.6.0"]
categories = ["shortcuts"]
+++

### Estimate after the run

{{< figure src="/images/ui/shortcuts-estimate-after.png" alt="Estimate after the shortcut run" position="center" style="border-radius: 8px;" >}}

The shortcut now runs without the message. RsyncUI estimates the tasks, synchronizes the ones with changes and quits by itself when done. A new estimate in RsyncUI afterwards shows zero changes for all tasks: the shortcut has synchronized *GitHub backup*.

#### The log record

{{< figure src="/images/ui/shortcuts-log-record.png" alt="Log record written by the shortcut" position="center" style="border-radius: 8px;" >}}

The **Logs** tab in the task inspector for *GitHub backup* has a new record at the top (*410 files : 11.3 MB*), written by the shortcut run just like a run inside RsyncUI.
