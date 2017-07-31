_Note from author: this text was written, before I even started on the project. Some things mentioned below have been implemented slightly different._

I want to build a simple-to-use audio player for my little daughter (almost two years old), as she loves listening to music and singing and dancing along. Little as she still is (oh my, but they grow up so fast :-), the "user interface" as well as the device itself need to be as simple and robust as possible.
 
Also, as she loves rummaging through her childrens' music CDs and finally picking one to listen to, I want to preserve this experience of going through a collection of something physical for her. But when CDs and little kids meet, sooner or later the result will be a scratched or even broken CD and a crying kid. So CDs just won't do.
 
The idea of blast is to build kind of an active speaker system similar to these bluetooth boom boxes so popular nowadays with a Raspberry Pi as audio source. So, where's this "physical media" I've been talking about. This comes in via small plywood cards with an image (usually a CD cover image) and a QR code printed on it. A card like this just needs to be put into a slot in blast (any two year old can manage this) and the music starts playing, simple as that. No menu, no buttons (at least not to begin with), no cables, no displays and no drawers, just this little slot.

A RPi camera will read the QR code and the software will start playing the music or whatever is connected to the code.
Volume will be controlled by a KY-040 rotary encoder. I think I will build in a function to pause via the encoders pushbutton and in pause mode a left or right turn on the knob will skip backwards and forwards, but this is not necessary for essential operation, i.e. playing complete albums.
 
For portability reasons, the power supply will consist of a powerbank delivering the 5V for RPi and a DC-DC step-up converter generating the 12V for the audio amplifier board, which will be a Sure Electronics 2x8W device. The only other switch aside from the rotary knob will be for switching off power completely.

For power saving reasons, HDMI and USB and thus WiFi and LAN, will be disabled by default. It will be possible to enable it by a long push of the rotary button, which will then initiate a synchronisation between my NAS server and blast, downloading new media to the SD card. WiFi will remain enabled for a couple of minutes and will then be deactivated, if there is no ssh connection active.
 
As the camera will have to read the QR code inside the housing, it needs a light source. I will employ a small USB LED light for that. It is bright enough and I save additional electronics for power supply, as USB port can deliver way more current than GPIO pins. Switching usbpower on will switch on the light. But what will switch on usbpower? 
I'm thinking a small lever switch activated by the QR card should do. I'm planning to use 6mm poplar plywood for the QR cards with same dimensions as a standard compact cassette case (around 110x70mm), that will result in a weight of around 20g per card, so plenty to activate a micro switch.

The speakers will be small TQWT types with Sica 3,5 H 1 CS broadband woofers designed by [Der Akustische Untergrund](https://www.der-akustische-untergrund.de/speakers/projects-for-beginners/d-a-u-sica-mini-tqwt/). They are nice and small but still have some bass to speak of. I will build them individually and then connect them by the housing for the electronics. I know that this won't be real stereo, as the distance will be to small, but for the application it should do ;-)

This page will be updated at regular intervals as the building progresses. When the project is done, source code and detailed hardware description will be uploaded. 