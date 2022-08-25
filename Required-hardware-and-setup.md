# Required hardware
My own hardware is the following:

* Raspberry PI : 3B headless
* a launchpad connected to MIDI IN and MIDI OUT: Novation Launchpad Mini
* a soundcard connected to audio IN and OUT: Alesis IO2

Of course, any model of Raspberry greater or equal to 3B should work.
Similarly, any USB soundcard will work; and any MIDI control surface, as long it is MIDI.

Diagram of the setup:

![](https://github.com/denybear/synthi/blob/main/pictures/Picture2.png)

  
For those who want to know what are the logical connections:

![](https://github.com/denybear/synthi/blob/main/pictures/Picture3.png)

# Setup
## Installing OS and software and boocli
First, you need to setup a "headless" Raspi as well as install Jack audio, a2jmidid, ligconfig9 and boocli.
In order to do this, please refer to the [instructions.](https://github.com/denybear/boocli/wiki/Required-hardware-and-setup)
You can also do the software optimization as explained.


## Install synthi
Do the following steps in order to install synthi on top of your boocli installation


## Non-headless installation
Of course, if you don't want an headless install, boocli and synthi work fine as well.  
On my side, I have configured qjackctl so a2jmidid is launched automatically.  
I won't go into details on the installation / configuration, I am just sharing my qjackctl setup and graph (assuming qjackctl and boocli are running; note that boocli should be started after qjackctl).  

![](https://github.com/denybear/boocli/blob/main/pictures/picture22.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture23.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture24.png)

