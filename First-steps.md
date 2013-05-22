PoisonConvert only works properly if you do a little preparation on your Synology-NAS:

## Log in to your DiskStation via SSH
You can use any program that will do the job (e.g. putty on windows, terminal on 
OS X).

 User: root

 Password: Your admin-password

## Download developer tools via ipkg
Make sure you have ipkg installed on the diskstation. Numerous tutorials can be found on the web.  If you have done that, install the developer-tools:

`ipkg update`

`ipkg install optware-devel`

## Compilling ffmpeg 
The program needs ffmpeg installed on your DiskStation. Unfortunately, in most cases, there is an outdated version of ffmpeg installed that doesn´t understand the „new“ syntax (e.g. „-c:a“ instead of „acodec“). I´ve written a tutorial on how to compile a newer version of ffmpeg on the diskstation for the DS 213 and similar models that use the same arm-processor. However, if you have another NAS and a little linux-knowledge, adapting the guide should not be a problem. There are some tutorials for other processors on the web as well. Here is a link to my tutorial:
http://forum.synology.com/enu/viewtopic.php?f=37&t=64609
Compiling ffmpeg will bring you ffprobe and qt-faststart on the DiskStastion too.