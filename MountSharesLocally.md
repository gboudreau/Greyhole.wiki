# Mounting Greyhole shares locally

Mounting your Samba shares locally is useful when you are using Greyhole, and want to write or in any way work with those files locally. Greyhole data should only be accessed through shares, so mounting those shares locally is an easy way to work with Greyhole data safely.

1. Install the following SysV init script in /etc/init.d/mount_shares_locally:<br/>
Ubuntu/Debian:
```
sudo curl -o /etc/init.d/mount_shares_locally https://gist.github.com/gboudreau/1099419/raw
```
or Fedora/CentOS: 
```
sudo curl -o /etc/init.d/mount_shares_locally https://gist.github.com/gboudreau/1876068/raw
```
This script needs `/sbin/mount.cifs`, so make sure to install `cifs-utils` or similar, as needed.

2. Make the init script executable, and install it:
```
sudo chmod +x /etc/init.d/mount_shares_locally
sudo update-rc.d mount_shares_locally defaults
if [ -f /sbin/chkconfig ]; then sudo chkconfig --add mount_shares_locally; fi
```

3. Edit `/etc/init.d/mount_shares_locally`, and replace `your_username` with the user you'd like to mount the shares.

4. Create a `/home/your_username/.smb_credentials` file, with the following content:

     username=your_username<br/>
     password=your_password<br/>
     domain=HOME

5. Try mounting the shares using: `sudo /etc/init.d/mount_shares_locally start`

You will find the mounted shares in `/mnt/samba/*`