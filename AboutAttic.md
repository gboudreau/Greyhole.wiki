#About the Greyhole attic

## Introduction

In Greyhole, the attic is used like a Recycle Bin, or Trash.
That means you'll need to manually empty it once in a while.

To do so, use the _--empty-attic_ parameter of the _greyhole_ command.

Another option, detailed below, is to create a _Greyhole Attic_ share. If such a share exists, Greyhole will show you your attic content on that share, which will allow you to see and manage your attic remotely, without having to use a command line.

## Details

* This option was added in version 0.6.28.

* The share can be named _Greyhole Attic_, _Greyhole Trash_, or _Greyhole Recycle Bin_ (case sensitive).

* You'll need to enable Greyhole on that share, by adding the _dfree command_ and _vfs objects_ directives in the share section of your smb.conf.

* That share doesn't need to appear in your greyhole.conf, but even if it does, the values specified will simply be ignored, since that share has a special status, and won't be used like other Greyhole share.

* Only files moved into the attic after you created this share will appear on it, so it's a good idea to empty the attic using the command line, once you created the share.