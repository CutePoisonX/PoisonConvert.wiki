PoisonConvert only works properly if you do a little preparation on your Synology-NAS:

## Log in to your DiskStation via SSH
You can use any program that will do the job (e.g. putty on windows, terminal on 
OS X).

 User: root

 Password: Your admin-password

## Compilling ffmpeg 
The program needs ffmpeg installed on your DiskStation. Unfortunately, in most cases, there is an outdated version of ffmpeg installed that doesn´t understand the „new“ syntax (e.g. „-c:a“ instead of „acodec“). So you have to install ffmpeg yourself. In order to simplify this process, I've written a script that installs ffmpeg together with libx264 and libfaac on Synology DiskStation. Please check out this thread:
[Automatic installation of x264, ffmpeg, etc...](http://forum.synology.com/enu/viewtopic.php?f=37&t=89787&sid=d8538ee9b91e1430a41102ff059f2130).

Compiling ffmpeg will bring you ffprobe and qt-faststart on the DiskStastion too.

## For versions <1.4.1: install ipkg
Make sure you have ipkg installed on the DiskStation. Numerous tutorials can be found on the web (like: [link](http://forum.synology.com/wiki/index.php/Overview_on_modifying_the_Synology_Server,_bootstrap,_ipkg_etc)).  If you have done that, install ipkgs bash:

`ipkg update`

`ipkg install bash`

## Since version 1.4.1
Ipkg is not required anymore.
You can use the Synology installer script to automatically install PoisonConvert on your DiskStation (take a look at the readme for more information).