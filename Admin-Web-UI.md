Greyhole includes (since 0.15) a web UI that can be used to monitor and administer your Greyhole installation.

The web UI can be used by anyone during [initial setup](https://github.com/gboudreau/Greyhole/wiki/Initial-Setup-Web-Wizard), but requires a donation for continued use.  
For licensing details, see the [web-app/LICENSE.md](https://github.com/gboudreau/Greyhole/blob/master/web-app/LICENSE.md) file.

To access the web UI, run the PHP built-in server using: `sudo php -S 0.0.0.0:8012 /usr/share/greyhole/web-app/index.php`  
Then use your browser to access [http://server_hostname_or_ip:8012](http://server_hostname_or_ip:8012)

Note that running as root (using `sudo`) is required if you want to use the web UI to modify `smb.conf` or `greyhole.conf` config options.
If you just want to monitor/view, you do not need to execute the web server as root.

If you'd like to always run the web UI on boot, you can use a cron job (`sudo crontab -e`, and add `@reboot php -S 0.0.0.0:8012 /usr/share/greyhole/web-app/index.php`), or use `/etc/rc.local`, or SysV/Upstart.

## Screenshots

<kbd><img src="https://user-images.githubusercontent.com/370329/92415846-c7b90a00-f128-11ea-82fc-f60a6a85747c.png" alt="Greyhole Status" /></kbd>

<kbd><img src="https://user-images.githubusercontent.com/370329/92418332-fc32c300-f134-11ea-95a6-788bc648356a.png" alt="Balance Status" /></kbd>

<kbd><img src="https://user-images.githubusercontent.com/370329/92415263-229d3200-f126-11ea-86b7-41c17782b8de.png" alt="Monitoring your storage pool" /></kbd>

<kbd><img src="https://user-images.githubusercontent.com/370329/92415289-38aaf280-f126-11ea-9dd9-5029cbda5b3a.png" alt="Monitoring Samba Shares (`/etc/samba/smb.conf`)" /></kbd>

<kbd><img src="https://user-images.githubusercontent.com/370329/92415459-f209c800-f126-11ea-8308-a673a9db08d2.png" alt="Visualize your disk usage" /></kbd>

<kbd><img src="https://user-images.githubusercontent.com/370329/92415317-50827680-f126-11ea-91f7-830ccd6b862b.png" alt="Modifying your Greyhole config (`/etc/greyhole.conf`)" /></kbd>
