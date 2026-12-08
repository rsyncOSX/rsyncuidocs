+++
author = "Thomas Evensen"
date = "2025-01-30"
weight = 15
title =  "Latest version of rsync"
tags = ["rsync version"]
categories = ["general information"]
lastmod = "2025-01-30"
+++

The default `/usr/bin/rsync` differs between macOS versions:

- **macOS Sonoma**: Uses rsync version 2.6.9 (released November 2006)
- **macOS Sequoia and later**: Use `openrsync`, a BSD-licensed implementation compatible with rsync protocol 29 and version 2.6.9

<div class="alert alert-secondary" role="alert">

Install the latest version of rsync (version 3.x) to get the full benefit of RsyncUI. Some features, such as snapshots, need it.

</div>

### Check which rsync you have

```bash
rsync --version
```

The first line shows the version. `openrsync` or `2.6.9` means you are using the built-in version.

### Installing rsync via Homebrew

Install the latest version using Homebrew:
```bash
brew install rsync
```

After installation, configure RsyncUI:

1. Navigate to Settings and select *Rsync and path*
2. Enable *Rsync ver3.x*
3. RsyncUI sets the correct path automatically: `/opt/homebrew/bin` on Apple Silicon, `/usr/local/bin` on Intel Macs

**Note:** *Snapshot* and *Remote pull* tasks require rsync 3.x; the built-in version does not support them.