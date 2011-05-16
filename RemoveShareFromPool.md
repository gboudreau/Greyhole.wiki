# How to remove a share from the Greyhole pool

## Introduction
If you ever want to remove a share from the Greyhole pool, simply removing references to that share from greyhole.conf probably won't be enough for you.

Just doing that, Greyhole will simply stop touching those files. It will **not** move the files out of the pool in any way.

If you ever want to remove files from the pool, here's what you can do.

## Details
You'll want to move the files manually, from the storage pool directories, into your shared directory.

The example below would be to move the files out of the storage pool directories (/var/hda/drives/`*`/gh/) and into the movies share (/var/hda/files/movies/):

```
find /var/hda/files/movies/ -type l -delete
cp -r /var/hda/drives/*/gh/Movies/* /var/hda/files/movies/
```

Once you're done, make sure all your files are correct in /var/hda/files/movies/, before deleting /var/hda/drives/`*`/gh/Movies/ :

```
rm -rf /var/hda/drives/*/gh/Movies/
```