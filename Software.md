The following software have been included into the MeshBox.

**Operating system + Player**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/LibreElec_Kodi.png" align="right" width="360" height="180">

As player, Kodi was chosen due to its versatility, the variety of (audio) plugins which are available for it thanks to the huge community behind it and for its friendly user interface. It also extends the controlling possibilities for MeshBox by providing access via web interface and the official mobile app Kodi Remote (a.k.a. KORE).

As operating system, among all Kodi distributions, I chosed LibreElec because, based on its design philosophy: Just Enough OS for Kodi, it has a very low overhead => it runs well even on underpowered hardware. It is also a very stable platofrm and it has very short boot time and shutdown time.

<br>
<hr>

**MeshButtons**

In order to be able to use the rotary encoders and push buttons with Kodi under any Linux platform, I have developed a C++ program (service) which reads the GPIO and sends commands to Kodi’s Event Server. More details about it can be found here.

Control via display's touchscreen is currently not available because there is no driver support from the manufacturer for LibreElec, only for Raspbian. In order to make this functionality available for the MeshBox, I will try, in the future, to port the touchscreen driver from Raspbian to LibreElec.
