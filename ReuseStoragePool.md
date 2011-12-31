# How to re-use Greyhole data drives on a different OS

## Introduction
Sometimes, you might want to re-use hard drives that are part of a Greyhole storage pool on a different system.
Mostly, that would be useful when re-installing your OS, or moving your data drives in a new machine.

## Procedure
Notes:
* If you can, keep a copy of your greyhole.conf and smb.conf from your old system. It will simplify some of the steps below.
* It's safer to install the new OS without the Greyhole data drives connected, just in case your distribution defaults to creating a LVM using all the connected drives!

1. Mount your data drives. If you can re-mount them at the locations they were mounted before, you'll save time later, but this isn't mandatory.

1. Install Greyhole.

1. Either copy your greyhole.conf rom your old install, or re-configure greyhole.conf to fit your setup.
In particular, you'll want to configure the _storage_pool_drive_ and _num_copies_ options to match your old setup.

1. 