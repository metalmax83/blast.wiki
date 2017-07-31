In principle, operation is dead simple. When powered up, just put one of the plywood cards in the slot, then blast will start playing the corresponding audio. 

So, how does it work? On the card below the CD-cover, there is a QR code encoding a string "[Artist] - [Album]". Inserting the card triggers a switch connected to RPi. RPi then fires up an LED and takes a photo with the camera. Light is switched off again and RPi then looks for a QR code in the photo and tries to decode it. 
Once decoded, RPi generates a path from this string and checks if it exists on its SD card. If this is the case, it collects all mp3 files from this folder and starts playing them in track order.
If it does not find the path, it connects to as NAS server in my home network and downloads the files via scp from there, provided there is an active WiFi connection, i.e., blast is currently "at home".
This gives the advantage of not needing access to the device to add new media to it. I just put the files on my NAS in the appropriate path and make one of the plywood cards. That's all, the rest will happen automatically.

Software is basically just one little Python script started up automatically after boot routine. Except for the volume knob, everything works without interrupts in a polling loop with 200ms. Playing audio is realized by [pygame](https://www.pygame.org), QR decoding is done by [qrcode](https://pypi.python.org/pypi/qrcode), the volume knob is interfaced by [KY040](https://github.com/martinohanlon/KY040). All in all, that's about 200 lines of code, so none-to-complicated.

The volume knob also has a pushbutton integrated. It will pause the audio. When paused, turning the knob does not change volume, but skips tracks backwards and forwards.