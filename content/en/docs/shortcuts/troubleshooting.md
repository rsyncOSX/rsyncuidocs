+++
author = "Thomas Evensen"
title = "Unknown Action in Shortcuts"
linkTitle = "4. Troubleshooting"
date = "2026-12-08"
weight = 40
description = "What to do when a shortcut shows Unknown Action."
tags = ["shortcuts","siri","spotlight","version 3.6.0"]
categories = ["shortcuts"]
+++

If a shortcut shows *Unknown Action* and stops with *The operation couldn't be completed. (WFActionErrorDomain error 1.)*, Shortcuts cannot load the RsyncUI action from macOS. There are two known causes.

### 1. The App Intents service has lost its database

macOS has lost the database of App Intents. The service *linkd* keeps the actions of all apps in a database. If that database is gone, Shortcuts lists the RsyncUI actions but cannot load them. This is a macOS problem, and it can affect actions from other apps too. Restart the services in Terminal. macOS starts them again by itself:
```bash
killall linkd siriactionsd
```
The message *No matching processes belonging to you were found* only means one of the services was not running, and can be ignored. If this does not help, log out and back in, or restart the Mac.

### 2. macOS uses another copy of RsyncUI

macOS has matched the action to another copy of RsyncUI. This can be an older version, a mounted RsyncUI disk image or an Xcode build. Eject all mounted RsyncUI disk images, delete or move away other copies of RsyncUI.app, and keep the copy in */Applications*. Then register it again:
```bash
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -f -R /Applications/RsyncUI.app
```

### After either fix

Quit Shortcuts, open RsyncUI from */Applications* once and quit it. In the shortcut, delete the *Unknown Action* step with the ✕ and add **Synchronize Tasks** (or **Estimate Tasks**) again. A step that is already in a shortcut is not repaired automatically.

To see which copies of RsyncUI macOS knows about:
```bash
/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister -dump | grep -E "^path:.*RsyncUI\.app \("
```
A copy you cannot delete can be unregistered with `lsregister -u "<path to RsyncUI.app>"`.
