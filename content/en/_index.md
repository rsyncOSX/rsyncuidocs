---
title: RsyncUI - a GUI for rsync
description: RsyncUI is a free macOS app that makes rsync easy to use, for synchronizing files to a local disk or a remote server.
---

{{< blocks/cover title="RsyncUI: rsync made easy on the Mac" image_anchor="top" height="full" >}}
<p class="lead mt-4 mb-5">A free, open source macOS app for synchronizing files with rsync.</p>
<a class="btn btn-lg btn-primary me-3 mb-4" href="/docs/">
  Get started <i class="fas fa-arrow-alt-circle-right ms-2"></i>
</a>
<a class="btn btn-lg btn-secondary me-3 mb-4" href="https://github.com/rsyncOSX/RsyncUI/releases/">
  Download <i class="fab fa-github ms-2"></i>
</a>
{{< blocks/link-down color="info" >}}
{{< /blocks/cover >}}

{{% blocks/lead color="primary" %}}
RsyncUI is a free macOS app for synchronizing files with rsync, to a local disk or a remote server.

It is built with *Swift* and *SwiftUI* for macOS Sonoma and later, and is *signed* and *notarized* by Apple.
RsyncUI builds and runs the rsync commands; rsync itself does the copying.

Install with Homebrew: `brew install --cask rsyncui`
{{% /blocks/lead %}}

{{% blocks/section color="dark" type="row" %}}

{{% blocks/feature icon="fa-solid fa-arrows-rotate" title="Local and remote sync" url="/docs/tasks/new-tasks/" %}}
Synchronize to an attached disk, or to a server on your network or the internet using SSH keys.
{{% /blocks/feature %}}

{{% blocks/feature icon="fa-solid fa-clock-rotate-left" title="Snapshots" url="/docs/core-features/snapshots/" %}}
Keep earlier versions of changed and deleted files, and restore them when you need to.
{{% /blocks/feature %}}

{{% blocks/feature icon="fa-solid fa-magnifying-glass" title="Verify before you run" url="/docs/getting-started/getting-started/" %}}
Every task can be checked with a dry run first, so you see exactly what rsync will change.
{{% /blocks/feature %}}

{{% /blocks/section %}}
