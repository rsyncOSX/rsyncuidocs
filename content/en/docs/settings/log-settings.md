+++
author = "Thomas Evensen"
date = "2025-02-05"
title =  "Log settings"
tags = ["logging"]
categories = ["usersettings"]
+++

After changing a setting, save the changes to keep them next time you use RsyncUI.

{{< figure src="/images/usersettings/logsettings.png" alt="" position="center" style="border-radius: 8px;" >}}

**Check for error in output:**

- default: off
- if the word "error" is found in rsync output, you are notified

**Add Summary log record:**

- default: on
- a summary of each synchronization is added to the log records; view them in the **Logs** tab of the task inspector

**Skip time delay for URL-triggered sync**

- default: off
- if on, estimated tasks triggered by URL-actions will synchronize without any chance to abort

**Hide the Sidebar on startup**

- default: off
- the sidebar can be hidden; when on, the sidebar is hidden when RsyncUI starts

**Observe mounting of external drives**

- default: off
- automatic profile selection when RsyncUI detects a new mount of a local attached disk

**Continue if a volume is not mounted**

- default: off
- **new in version 3.6.1 test build**
- if off, estimate and synchronize stop at the first task that fails, as before
- if on, a task that uses a local disk under `/Volumes` that is not mounted is skipped, and estimate and synchronize continue with the other tasks
- the task is only skipped when `rsync` fails and the volume is missing; any other error still stops the run
- only local paths are checked: the source, and the destination of local tasks
- skipped tasks are not synchronized, get no log record, and keep their last run date
- when the run is done, one message lists the tasks that were not synchronized and the volume each one needs
- the *Estimate Tasks* and *Synchronize Tasks* Shortcuts actions are not affected

**Always show estimate summary**

- default "on"
- after an estimate, by selecting the Magic Wand on toolbar Synchronize task view, always present the summarized view

**Suppress missing stats warnings**

- default: off
- stats is the summarized output from rsync; if on, RsyncUI notifies if stats are missing after termination

**Validate rsync arguments**

- default: on - validates default parameters
- if the `--delete` parameter is included in the task configuration, the validation checks its presence or absence based on the task's state, which specifies whether a delete operation is required
- other default validated parameters include `--archive`, `--compress`, and `--dry-run`
  - the `--archive` parameter is always enabled
  - the `--compress` parameter is only applicable for remote tasks
  - if the user requests an estimate, the validation checks that the `--dry-run` parameter is included within the arguments

**Confirm execute**

- see below

**Error Output from rsync:**

Sample of an error in output from rsync. If the switch "Check for error in output" is enabled, RsyncUI writes the output to the log file and alerts the user about any errors in rsync.

The log file is stored at `$HOME/.rsyncosx/<macserialnumber>/rsyncui.txt`. The log file can be opened from the main view.


#### Confirm Execute

This option is only available if version 3.x of `rsync` is enabled.

The confirm dialog appears when the number of files to synchronize is comparable to a new task. Sometimes a remote server or local disk becomes unavailable or you forget to attach it. If you start a synchronize task when the destination is unavailable, `rsync` may think it's a new full sync and prompt you to confirm or abort.

If a remote server is unavailable, `rsync` will likely complain and generate an error. If the `check for error in output` option is enabled in the user settings, the `rsync` error messages will be written to the log and an Alert will be displayed.

If a local disk is not attached, `rsync` will attempt to synchronize the data to the `/Volumes/` directory on your Mac. This directory is typically where macOS mounts local attached disks.
```bash
/dev/disk5s2 on /Volumes/Import bilder (apfs, local, nodev, nosuid, journaled, noowners)
/dev/disk6s1 on /Volumes/Backups (apfs, local, nodev, nosuid, journaled, noowners)
```
If the local attached volume is not connected, the estimate may interpret this as a new synchronize task. If you have simply forgotten to attach the disk, you do not want `RsyncUI` to synchronize data to the `/Volumes` directory.

