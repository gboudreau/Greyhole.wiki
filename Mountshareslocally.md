# Mounting Greyhole shares locally

Mounting your Samba shares locally is useful when you are using Greyhole, and want to write or in any way work with those files locally. Greyhole data should only be accessed through shares, so mounting those shares locally is an easy way to work with Greyhole data safely.

1. Install the following SysV init script in /etc/init.d/mount_shares_locally
  * For [Fedora](http://dl.dropbox.com/u/3022105/Amahi/mount_shares_locally)
  * For [Ubuntu](https://raw.github.com/gist/1099419/b22416928d0291ca6268829cb9e5221efe0cbf3d/mount_shares_locally)

This script needs `/sbin/mount.cifs`, so make sure to install cifs-utils or similar, as needed.

2. `chmod +x /etc/init.d/mount_shares_locally; update-rc.d mount_shares_locally defaults; chkconfig --add mount_shares_locally`

3. Edit `/etc/init.d/mount_shares_locally`, and replace _your_username_ with the username you'd like to mount the shares.

4. Create a `/home/your_username/.smb_credentials` file, with the following content:

     username=your_username<br/>
     password=your_password<br/>
     domain=HOME

5. Try mounting the shares using: `service mount_shares_locally start`

You will find the mounted shares in `/mnt/samba/*`