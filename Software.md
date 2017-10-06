The RPi is equipped with the lightweight version of raspbian. Few components need to be added for my script to run:

* [qrtools](https://github.com/primetang/qrtools)
* [KY040.py](https://github.com/martinohanlon/KY040)

That's it. 

The script itself is none to complicated. Basically, it employs the well known mplayer to play the mp3 files. I don't use a wrapper class for it, but call it directly via os.system(). The control is done by a fifo, to which I write to by also calling os.system() and then using echo, e.g.:

    os.system("echo pause > mplayerfifo")

So, how does the script work? There is one class that handles it all. At heart is the mainloop() function. It has an while loop in it, that is executed every few hundred milliseconds. It is responsible for checking if there is a card inserted or not. I could have done that via interrupt also, but i figured that this is not really time critical and it is simpler the way I did it. The only interrupts are for the rotary encoder.

Also, there is the function readQR(). As can be guessed by its name, it takes a picture with the camera, tries to decode any QR code in it and then handles the string parsing to look in the proper location for the files to be played. If the files cannot be found, it tries to download them from a network location which is to be specified by the user in the global constants. At the end, it checks wether a playlist for this folder exists and creates one if this is not the case.
It returns True if everything is ok. 

Directly after this, the play() function is called, which is pretty self explaining.

Almost all other functions are not called from mainloop, but depending on the interrupts triggerd by the rotary encoder. Most are pretty simple.

Two exceptions need more detailed explaining: 
* checkForWiFi()
* rename()

## checkForWiFi() 
does the following: it looks in the media folder for a wlan.txt file. If it finds one, it interpretes the first line as an SSID and the second line as the corresponding password. It then gathers two config files from the linux system: /etc/network/interfaces and /etc/wpa_supplicant/wpa_supplicant.conf. It changes the permissions, edits the files, changes the permissions back and copies them back to the original locations. Why all that nonsense you ask? Rightly so!
I do not have any ports (usb or otherwise) on the outside, so for interfacing blast, it has to be in a WiFi network, if I do not want to open it all the time. The media folder is configured as a read/write SMB share at startup. At first, this was only for adding media, but then I thought, why not use it to get WiFi information into the device.

So, what happens if you are far from any network listed in the config files and need to access blast? There is kind of a fallback network stored in the configs. Just take your smartphone, set it to hotspot mode with the according SSID and password and, voila, you have access to blast. 

For this approach to work, the above mentioned config files have to be configured to operate wlan0 in roaming mode. Just google it, there are tons of instructions on how to do that.

## rename()
walks through the media folder an eliminates any umlauts, ß and most importantly white spaces from folder and filenames.
I do that as a workaround, for mplayer showed some pretty unexpected behaviour when dealing with this kind of stuff. After hours of futily trying to find a solution, I thought "F*** it!" and opted for this workaround. It's pretty dirty, because parts of it are also done in the readQR() function, so perhaps I'll clean it up some time. But it works!

## Todos for getting the script to run
* Build blast (actual building with saws, hammers, glue and whatnot... ;-) )
* Install qrtools.
* Configure WiFi to operate in roaming mode.
* Create a folder /home/pi/blast and put the script, KY040.py and a fifo named "mplayerfifo" in it.
* Create a folder ./media inside it.
* Share this folder with read and write permissions and put your media files into it. Folder structure is ./artist/album/, track naming does not matter.
* Create a crontab with @reboot in the beginning to call the script at boottime.
* Make some plywood cards like these for your media:
![](https://github.com/metalmax83/blast/blob/master/Pictures/IMG_20170727_201328.jpg)
* Give the box to your little kid and enjoy the shining eyes and laughter. :-)
