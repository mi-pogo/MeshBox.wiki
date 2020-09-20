Welcome to the MeshBox wiki!

MeshBox is a retro style ghetto blaster with modern capabilities.
<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/MeshBox.jpg" align="right" width="320" height="200">
<p>The reason I decided to build it is due to a big passion for music and high fidelity audio, attraction to retro look and heavy addiction to new technologies, therefore I decided to combine all these into this wonderful piece of hardware which I decided to call it MeshBox (at the insistence of my fiancee who, by the way, significantly contributed in building the entire thing)</p>
<p>Media can be played from three main sources: USB drives, Bluetooth streaming (from any phone / tablet) and Internet streaming services like Tidal, Spotify and radio casts.</p>
<p>Media refers to audio files and streams, although MeshBox is perfectly capable to play video files (or streams), it's primary function is to play audio.</p>
<p>The main hardware features of the MeshBox can be summarized as follows:</p>

* It is based on the latest Raspberry Pi 4 (2GB RAM edition).
* Audio is brought to life, in very high quality, by using amplifier hat HiFiBerry Amp2 and Focal RCX-130 car speakers.
* Visualization is done on a Waveshare 5 inch display, HDMI, 800x480 resolution.

All hardware is assembled in a sturdy case made of solid wood (18mm thickness), built in house, which significantly contributes to the overall quality of the sound.

The functions of the MeshBox can be controlled in various ways:
* Rotary encoders + Push buttons
* USB Remote control - all types will work as long as they are USB HID compliant
* Any USB keyboard + mouse combo

The software engine which was chosen to power the MeshBox is Kodi, via the latest version of LibreElec distro. Kodi was chosen due to its versatility, the variety of (audio) plugins which are available for it thanks to the huge community behind it. It also extends the controlling possibilities for MeshBox by providing access via web interface and the official mobile app Kodi Remote (a.k.a. KORE).

In order to be able to use the rotary encoders and push buttons with Kodi under any Linux platform, I have developed a C++ program (service) which reads the GPIO and sends commands to Kodi’s Event Server. More details about it can be found here.

<p>Control via display's touchscreen is currently not available because there is no driver support from the manufacturer for LibreElec, only for Raspbian. In order to make this functionality available for the MeshBox, I will try, in the future, to port the touchscreen driver from Raspbian to LibreElec.</p>