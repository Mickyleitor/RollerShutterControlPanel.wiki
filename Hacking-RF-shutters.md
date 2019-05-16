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

## Interfacing via Mechanical switchs.
As you can see the factor limiting here is the space available for the whole system.
With this in mind, I modelled the environment with high accuracy to visually placing all elements before make any bought or just to know the viability of the project.
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/3dmodel/WireframeRelays3D.png" width=360/>
</p>
The conclusion I reached was that with this approach I will get a bunch of relays occupying a lot of space (also I wonder if it'll impact in the temperature inside), an annoying "click" sound everytime the system close or open the shutter.

Note: In that moment I never produced a pcb so maybe I could do the pcb containing the relays even more compacted would be an affordable approach later.

## Interfacing emulating Radio frecuency emitter.