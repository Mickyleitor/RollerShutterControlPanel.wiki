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

## Interfacing via Mechanical switchs
As you can see the factor limiting here is the space available for the whole system.
With this in mind, I modelled the environment with high accuracy to visually placing all elements before make any bought or just to know the viability of the project.
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/3Dmodel/WireframeRelays3D.png" width=360/>
</p>
The conclusion I reached was that with this approach I will get a bunch of relays occupying a lot of space (also I wonder if it'll impact in the temperature inside), an annoying "click" sound everytime the system close or open the shutter and I  thought if there are other way to manipulate the shutters.


_Note: In that moment I never produced a pcb so maybe I could do the pcb containing the relays even more compacted would be an affordable approach later._

## Emulating a Radio frecuency hand transmitter
All my shutters was installed with its own hand transmitter and I know that almost every of this kind of controller have a rolling key algoritm for encrypt the messages. This rolling key is checked in both ends (shutter and hand transmitter) and make sure the subsecuent key sent by the other end follow a pseudo-random key according to a known generator.

Theorically we could decrypt the message and emulate the hand transmitter at our own, check [Veritasium channel](https://www.youtube.com/watch?v=CNodxp9Jy4A) applying the same principle to open a garage.

### Getting the signal
I connected my Yaesu VR-120D scanner frecuency tunned on 433 Mhz to my PC using a 3.5 mm audio jack, configured the line as microphone device and waiting to get a good quality in the received signal.

As I'm not an audio expert I downloaded Audacity to record the signal and clearly see all the pulses in the message. I simply got one of the hand transmitter, tunned the scanner to 433 Mhz (I supposed this as it's where the vast majority of device are), start to record the audio and repeated the same command (from the hand transmitter) a lot of times.

And... this is what I get:
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Audacitymessage.jpg" width=720/>
</p>
Pretty cool, eh? 

### Replicating the signal
Inmediately I tried to replicate the command by using a cheap 433 Mhz receiver. For this I had another 3.5mm audio jack with free ends so I connected the audio L/R channel to the DATA pin of the module and both ground connections.

<p align="center">
  <img src="https://github.com/Mickyleitor/DomoticShutter/raw/master/Docs/Building/Opening.gif" width=360/>
</p>
It succesfully opened the shutter!!

This was the point where I thought something is going wrong with my predictions as it doesn't follow any rolling key.

Why? Because if it were a rolling key algoritm then the message may be different as what we replicated and the shutter controller wouldn't accepted the "replicated"-key as valid.

### Decrypting the signal
I tested again with three more commands and successfully worked so I researched a bit some non-rolling key algoritms but I'm not a security expert thereupon I choosed record the signal, save it and reproduce when needed.

It should be desirable, in the future, know the encryption algorithm so I can make a more efficient MCU memory usage.
### Recording all commands
I created an excel containing all bits for each message but this task wasn't easy and I needed to automate the proccess in someway. I measured the bit period which is approximately 490 uS (bitrate ~2 Kb/s):
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Audacitypulse.jpg" width=720/>
</p>
I looked carefully at the pattern and noticed that at the beginning and the final of each message there was the sequence "0000111100001111000011111111"
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Audacitypattern.jpg" width=720/>
</p>
Later, I created a program in arduino IDE to automate the proccess to get all messages saved in an excel. I know that the first bytes will be 0x0F0F0FF therefore I could listen all the time until the secuence is found, saving in a buffer all the 92 subsecuent bits with a 490 uS delay in every bit.
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Montaje2.jpg" width=360/>
</p>
It's literally a looped code delaying 490 uS and saving in an array the logic level state of the receiver pin from the 433 Mhz module, printing the array in the console so I can quickly save the 9 commands in a pair of hours:
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Excelmessages.jpg" width=720/></p>
<p align="center">
This datagram contains faked information for security reasons
</p>

### Making a prototype
The next step was modify the 3d model. Instead of using relays we will use radio modules so a proper representation of the new model could be something like this:
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/3Dmodel/WireframeRadio3D.png" width=360/>
</p>
All relays have been removed and a new PCB was developed for this purpose (see Schematics & Mechanical Drawings) but before any PCB manufacturing I wanted to be sure on the feasibility of the system so I did it in a pre-drilled plate.
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Demo1.gif" width=360/>
</p>

After some time programming the functions (and thinking on how to compact all key code information in an Atmega 328P), I sucessfully tested the Radio frecuency commands using the prototype:
<p align="center">
  <img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/Demo2.gif" width=360/>
</p>

Tested all RF functions and finished a Minimum Viable product I designed and produced a new PCB containing the RF modules so that's hopefully what will be used in the final product, there are more information of the [3D printing proccess](https://github.com/Mickyleitor/DomoticShutter/wiki/3D-Printed-parts) and the [new PCB](https://github.com/Mickyleitor/DomoticShutter/wiki/Schematics-&-Mechanical-drawings) in the wiki sections.
<p align="center">
<url=https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/PCB_FrontLCD.png><img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/PCB_FrontLCD.png" width=220/></url><img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/PCB_Front.png" width=220/><img src="https://raw.githubusercontent.com/Mickyleitor/DomoticShutter/master/Docs/Building/PCB_Back.png" width=220/>
</p>

### The future
As i'm advancing in the project I'm learning a lot of engineering knowledge ranging from 3d printing tricks to encryption algoritms. The most intuitive part of this was replicating the signal but as I wrote before, it should be better know the encryption algorithm so I can program a new way to generate the messages by using a library.