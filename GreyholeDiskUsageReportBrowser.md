# How to visualize used disk space in your storage pool

## Requirements
You will need Apache and PHP installed on your Greyhole server to use this script.

## Install
1. Download gh-du.php from https://gist.github.com/4173898
1. Make it available through HTTP.

Simply access it the script using your web browser, and you should see a nice visual representation of the disk space used by your files.
Note that all file copies are counted, so if your Videos share shows as 2TB, and you have num_copies=2 for that share, it means you have 1TB of Videos files x 2 copies = 2TB.

Screenshot: [![Screenshot](http://f.cl.ly/items/0O3d3c2G2I1v062k1b0e/gh-du-screenshot.png)](http://f.cl.ly/items/0O3d3c2G2I1v062k1b0e/gh-du-screenshot.png)