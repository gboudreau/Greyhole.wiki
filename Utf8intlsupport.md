# Issues with UTF-8 / accentuated characters?

Try those:
* Add the following lines in the [global] section of your smb.conf:
```
unix charset = UTF-8
display charset = UTF-8
```
* Add the following in your php.ini:
```
intl.default_locale = en_US.UTF-8
```