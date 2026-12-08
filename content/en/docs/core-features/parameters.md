+++
author = "Thomas Evensen"
date = "2025-01-30"
title =  "Parameters to rsync"
tags = ["parameters"]
categories = ["rsync parameters"]
+++

RsyncUI provides sensible defaults for synchronization. The defaults applied to a task depend on whether rsync runs over a network or to a local disk.

You can adjust the defaults. Task configurations store their parameters, including any task-specific SSH option, which overrides the global SSH setting.

<div class="alert alert-danger" role="alert">

Always verify the result after changing rsync parameters. Use the **Verify** tab in the task inspector; see [Verify a task](/docs/shortcuts/verify-and-allow/).

</div>

### Task-Specific Parameters to rsync

Parameters are set in the **Rsync Options** tab of the task inspector. Under *Additional rsync arguments*, click **Add Argument**, choose the argument in the picker and enter its value. Click **Save** when done. You are responsible for correctness—invalid values will cause rsync errors.

{{< figure src="/images/ui/inspector-rsync-options.png" alt="" position="center" style="border-radius: 8px;" >}}

Parameters to rsync are typically constructed as follows (examples only—`rsync` supports many options):

- parameter=value
	- `--exclude-from=/Volumes/home/user/exclude-list.txt` - exclude list for rsync
- parameters only
    - `--stats` - enables the display of statistics during the synchronization process
    - `--dry-run` - executes a simulated synchronization without modifying the files

For a comprehensive list of parameters for `rsync`, please refer to the official rsync documentation.

### Task-Specific SSH Parameter 

If you use default SSH keys and no custom SSH settings are configured in RsyncUI, the parameter `-e ssh` is appended so data is tunneled and encrypted. This applies only to remote tasks and restores.

Task-specific SSH parameters are set under *SSH connection* in the **Rsync Options** tab, and override global SSH settings.

- ssh-port: specify if ssh uses a port other than the default port 22
- ssh-keypath and identity file: typically, these are `.ssh/id_rsa`; set only if alternative ssh-keypath and identity file are to be used by ssh

<div class="alert alert-secondary" role="alert">

The values are marked red until validated OK. Refer to [*SSH keys and passwordless login*](/docs/ssh-setup/ssh-keys/) for information about validated values.

</div>

### Backup replaced files

The `rsync` command allows you to instruct it to save modified and deleted files in a separate backup directory prior to the synchronization process. Turn on **Backup replaced files** under *Destination behavior* in the **Rsync Options** tab to add the following parameters:

- `--backup` - Enables saving modified files
- `--backup-dir` - Directory where modified or deleted files are saved before synchronization

RsyncUI provides a default value for this parameter, but you can customize it as needed. For a synchronized directory named `<directory to synchronize>`, the default backup directory is `../backup_<directory to synchronize>`, which is relative to the synchronized directory.