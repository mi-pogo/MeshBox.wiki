The following hardware pieces have been used in order to build the MeshBox.

**Main embedded computer**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/RaspberryPi-4.jpg" align="right" width="240" height="180">

Raspberry Pi 4 is a credit card sized computer and is the latest iteration from Raspberry Pi Foundation and is responsible for running the software inside the MeshBox.
It was chosen over other similar SBCs, like Odroid and TinkerBoard, because of its much larger support and community behind it and, comparing with the previous version (Raspberry Pi 3)  because of its much better WiFi and Bluetooth reliability.
In terms of RAM capacity, the 2GB RAM variant was used for this setup which should be plenty for running MeshBox's daily tasks.

<br>
<br>
<hr>

**Amplifier**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/HiFiBerryAmp2.jpg" align="right" width="240" height="180">

HiFiBerry AMP2 was choosen for its very high quality audio output and high power (2 x 30 Watts) for such a small package. Furthermore, being a Class D amplifier -> due to its very high efficiency, it does not produce heat and that is something very important when placing it in an enclosure such as the MeshBox.
It connects to the Raspberry Pi 4 via the 40 pins GPIO slot and it communicates with it via I2S bus.
It receives power from an 12...20V external power supply and in turn it provides power to the Raspberry Pi 4 via GPIO 5V pins.

<br>
<br>
<hr>

**Speakers**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/Focal_RCX-130.jpg" align="right" width="240" height="180">

The brilliance of HiFiBerry AMP2 wouldn't come out without capable speakers. Being a long time admirer of Focal brand, of their innovative designs in home speakers, I couldn't resist to try one of their products from the car audio sector. Therefore, I chosed the Auditor RCX-130, a model with a coaxial design.
After many tests / auditions, the combination of these speakers with the AMP2 proved to be the perfect choice for MeshBox, as the resulted quality of the sound is excellent.
These speakers are rated for 50 Watts RMS power and 4 Ohm impedance.
For connecting to HiFiBerry speaker outputs 1,5 mm2 OFC quality cable from DAP audio was used.

<br>
<hr>

**LCD Display**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/LCDDisplay.jpg" align="right" width="240" height="180">

Waveshare 5 inch HDMI display was installed in MeshBox for visualization feedback and its touchscreen capability.
It connects to the Raspberry Pi via HDMI for video signal and via GPIO for touchscreen feedback.
Power is received via a separate regulator (not from Raspberry, nor HifiBerry).
Its quality is decent but any other display in this price range will do the same thing.

<br>
<br>
<hr>

**Rotary encoders and knobs**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/Rotary_Encoder_Knobs.jpg" align="right" width="341" height="180">

The control of the menus is done with the help of two rotary encoders from Sparkfun. The one from the right side (as you stand in front of MeshBox) is used for Up/Down navigation and Click while the other one has a double functionality: depending on a position of a switch (later about that) can be used either as Left/Right navigation and Click, or as Volume Up/Down and Mute.
Their pins (OutA, OutB, GND and Click) are connected to the GPIO pins of Raspberry Pi. We will see more details later about that in GPIO_Table.

<br>
<hr>

**Pushbuttons / switches**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/Buttons_2.jpg" align="right" width="341" height="180">

These illuminated buttons are also used for menu navigation and control. The one from the right side (as you stand in front of MeshBox) is momentary type and its navigation function is "Back" and the one from the left is non-momentary and (although it looks like a power button but it is not) it is used to switch the rotary encoder (from left) between "Left/Right/Click" and "Volume Up/Down/Mute" functionalities. Their pins (Out and GND) are connected to the GPIO pins of Raspberry Pi. We will see more details later about that in GPIO_Table.

<br>
<hr>

**Power supply**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/MeanWell.jpg" align="right" width="235" height="180">

The power source of the whole thing is a MeanWell GST90A19-P1M external adapter with 19V and 4.7A, providing a total of 90 Watts to the entire system. Since the HiFiBerry may eat up to 60W, RaspberryPi around 10W, display arround 2W this would total 72 watts -> this is well below the maximum 90W offered by the power supply, so we've some room left which is good.

<br>
<br>
<hr>

**Voltage regulator**

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/Regulator_2.jpg" align="right" width="239" height="180">

This is feeding from the external power supply and is necessary to provide separate power to display and leds of illuminated buttons in order not to interfere with HifiBerry and RaspberryPi power path.
It provides 5V and up to 4A output current, therefore is plenty enough since the display and leds from buttons together eat less than 1A.

<br>
<br>
<hr>

<p align="center"><b>Electrical schematic of MeshBox</b></p>

<p><img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/MeshBox_Electrical.jpg" align="left"><br></p>

<br>
<br>
<hr>

<p><br><br><br>And this is the GPIO Table with pin assignment of all components of MeshBox which connects to Raspberry GPIO pins.</p>

<img src="https://github.com/mi-pogo/MeshBox/blob/master/IMG/GPIO_PIN.jpg" width="320" height="397">

According to the electrical drawing legend:
<p><b>RE1</b> stands for Rotary Encoder 1.  It is used for "Volume Up/Down/Mute" or "Left/Right/Click" navigation functions depending on the Push Button 1 position.</p>
<p><b>RE2</b> stands for Rotary Encoder 2.  It is used for "Up/Down/Click" navigation functions.</p>
<p><b>PB1</b> stands for Push Button 1.  It switches RE1 between "Volume Up/Down/Mute" or "Left/Right/Click" navigation functions.</p>
<p><b>PB2</b> stands for Push Button 2.  It is used for "Back" navigation function</p>

This navigation functionality was achieved through the implementation of a dedicated software service called MeshButtons. More details about it can be found <a href="https://github.com/mi-pogo/MeshBox">here</a>.
