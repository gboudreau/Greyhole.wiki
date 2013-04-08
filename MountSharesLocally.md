# Mounting Greyhole shares locally

Mounting your Samba shares locally is useful when you are using Greyhole, and want to write or in any way work with those files locally. Greyhole data should only be accessed through shares, so mounting those shares locally is an easy way to work with Greyhole data safely.

1. Install the following SysV init script in /etc/init.d/mount_shares_locally: for [Ubuntu/Debian](https://raw.github.com/gist/1099419/mount_shares_locally), or [Fedora/CentOS](https://raw.github.com/gist/1876068/mount_shares_locally).<br/>
This script needs `/sbin/mount.cifs`, so make sure to install cifs-utils or similar, as needed.

2. Make the init script executable, and install it:
```
chmod +x /etc/init.d/mount_shares_locally
update-rc.d mount_shares_locally defaults
if [ -f /sbin/chkconfig ]; then chkconfig --add mount_shares_locally; fi
```

3. Edit `/etc/init.d/mount_shares_locally`, and replace _your_username_ with the user you'd like to mount the shares.

4. Create a `/home/your_username/.smb_credentials` file, with the following content:

     username=your_username<br/>
     password=your_password<br/>
     domain=HOME

5. Try mounting the shares using: `/etc/init.d/mount_shares_locally start`

You will find the mounted shares in `/mnt/samba/*`