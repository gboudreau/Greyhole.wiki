#About the Greyhole trash

## Introduction

In Greyhole, the trash is used like the Recycle Bin on Windows, or the Trash on Mac.
That means you'll need to manually empty it once in a while.

To do so, use the _--empty-trash_ parameter of the _greyhole_ command (or _--empty-attic_ in versions before 0.9.10).

Another option, detailed below, is to create a _Greyhole Trash_ share. If such a share exists, Greyhole will show you your trash content on that share, which will allow you to see and manage your trash remotely, without having to use a command line.

## Details

* This option was added in version 0.6.28.

* The share can be named _Greyhole Trash_, _Greyhole Recycle Bin_, or _Greyhole Attic_ (case sensitive).

* You'll need to enable Greyhole on that share, by adding the _dfree command_ and _vfs objects_ directives in the share section of your smb.conf.

* That share doesn't need to appear in your greyhole.conf, but even if it does, the values specified will simply be ignored, since that share has a special status, and won't be used like other Greyhole share.

* Only files moved into the trash after you created this share will appear on it, so it's a good idea to empty the trash using the command line, once you created the share.