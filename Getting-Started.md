# Getting Started

### How to Use:

The SFDL.net v3 Loader is very user friendly. Once you opened a SFDL File you can start downloading.

**How "Instant Video" works?**

To use the "Instant Video" function [VLC](http://www.videolan.org/vlc/) must be installed. Also in settings the "Instant Video" checkbox has to be active. Once those requirements are met, you can start downloading.
As soon as you loaded enough, you can press the Instant video Button in the toolbar. 
After pressing the button a flyout appears on the right, there you can choose, which video stream you want to watch.


**Which regular expressions are allowed in the settings for "file ignore"?**

For example:

To ignore all files that end with `.sfv` you can use this RegEx.  `.*\.sfv`

To ignore all files that contain the word `"sample" ` you can use this RegEx. `.*sample.*`

**Which file extension are blocked to improve users security ?**

In order to block this "photo.scr" malware all `.*\.scr` Files are ignored while downloading with the SFDL Loader v3.
Therefore the checkbox is default set in settings.
