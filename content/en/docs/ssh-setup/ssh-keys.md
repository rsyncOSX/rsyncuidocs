+++
author = "Thomas Evensen"
date = "2025-02-03"
title = "SSH keys and passwordless login"
tags = ["passwordless","ssh-key","remote servers"]
categories = ["ssh setup"]
+++

To synchronize to a remote server, RsyncUI requires passwordless SSH key authentication. Password-based authentication is not supported. SSH keys are more secure than passwords and allow RsyncUI to run unattended tasks without prompting.

### Quick path: default SSH key

If you already have a default key (`~/.ssh/id_rsa`) and use port 22:

1. Copy your public key to the server: `ssh-copy-id user@server`
2. Check that you can log in without a password: `ssh user@server`

That's all; RsyncUI needs no further SSH settings. For a custom key location or port, follow the steps further down.

### Default SSH keys

If you use the standard RSA key location (`~/.ssh/id_rsa`) and the default port 22, no extra configuration is needed in RsyncUI. RsyncUI detects the key automatically and appends `-e ssh` to the rsync command to tunnel and encrypt the transfer.

### Custom SSH keys

If you prefer a non-default key location or a custom port, you must create the key pair manually and tell RsyncUI where to find it.

RsyncUI passes custom key settings to rsync as:
```bash
-e "ssh -i ~/.keypath/identityfile -p NN"
```

where:

- `-i ~/.keypath/identityfile` is the SSH keypath and identity file
- `-p NN` is the port number (default 22)

For example, a custom keypath might look like:
```bash
~/.ssh_rsyncosx/rsyncosx
```

And the resulting rsync command RsyncUI builds would be:
```bash
/opt/homebrew/bin/rsync --archive --verbose --compress \
-e "ssh -i ~/.ssh_rsyncosx/rsyncosx -p 22" --stats \
/Users/thomas/Documents/ thomas@raspberrypi:/backups/Documents/
```

---

### Step-by-step: creating a custom SSH key pair

RsyncUI uses the standard tools `ssh-keygen` and `ssh-copy-id`. Run the following steps in Terminal.

<div class="alert alert-secondary" role="alert">

A custom keypath must have the form `~/.ssh_keypath/identityfile`: it starts with `~/` and contains at least two `/`. The SSH port must be a whole number. RsyncUI checks both before saving.

</div>

#### Step 1: Create the SSH directory
```bash
mkdir -p ~/.ssh_rsyncosx
chmod 700 ~/.ssh_rsyncosx
```

The `chmod` makes the directory readable only by you, which SSH requires.

#### Step 2: Generate the key pair
```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh_rsyncosx/rsyncosx
```

**Parameters explained:**
- `-t ed25519` — creates an Ed25519 key pair, the modern default (use `-t rsa` only for old servers that need it)
- `-N ""` — sets no passphrase
- `-f ~/.ssh_rsyncosx/rsyncosx` — specifies where to save the keys

#### Step 3: Copy the public key to the remote server
```bash
ssh-copy-id -i ~/.ssh_rsyncosx/rsyncosx.pub -p NN user@server
```

Replace `NN` with your SSH port (default 22), `user` with your remote username, and `server` with your server address.

#### Step 4: Verify the connection
```bash
/usr/bin/ssh -p NN -i ~/.ssh_rsyncosx/rsyncosx user@server
```

A successful login confirms the key pair is working. If it fails, check that `ssh-copy-id` completed without errors and that the permissions on `~/.ssh_rsyncosx` are correct.

#### Step 5: Configure RsyncUI

Open **Settings → SSH** and enter your custom keypath and identity file. RsyncUI will apply these settings to all remote tasks. You can also set per-task SSH parameters under *SSH connection* in the task's **Rsync Options** tab, which will override the global setting.
