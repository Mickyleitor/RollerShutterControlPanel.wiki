## Introduction
When I first looked up and start to research how I can interface with my shutters to develop a domotic system, I read the shutters instructions and basically there are two options to accomplish it, via wiring or radio-frecuency (using the hand transmitter).

There are about **6 buttons** in my room, two pairs per shutter (up and down). The images only shows 2 pairs because somehow the one who did the holes for the buttons moved 10 cm left.

So, my first thought was about commiting it via wiring... shouldn't be very hard, right?

<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/EmpotradoPared1.JPG" width=280/>
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/EmpotradoPared2.JPG" width=280/>
</p>
Technically speaking it's all about replacing the already-installed buttons by some kind of relay system to manage high power sources and interface them with a microcontroller.
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/EmpotradoPared3.JPG" width=360/>
</p>

## First approach
As you can see the factor limiting here is the space available for the whole system which is, by the way:
* A low cost high compacted microcontroller, like Arduino Mini Pro.
* Six electromechanical relays, precisely disposed in a way all fit well.
* A AC-DC Converter to power the microcontroller.
* A LCD 16x2 I2C device.
* Four mechanical buttons.
* An USB-TTL converter in case an OTA update on the software is needed.

With this in mind, I modelled the environment with highly measured accuracy to visually placing all elements before make any bought or just to know the viability of the project.