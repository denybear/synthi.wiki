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

1. Install fluidsynth library

		sudo apt install fluidsynth


After install, it may be that fluidsynth is not the right version (< 2.2.0). This is bad as synthi requires fluidsynth > 2.2.0
If this is the case, get the latest stable version of fluidsynth from [Github](https://github.com/FluidSynth/fluidsynth).
Then, follow [instructions](https://github.com/FluidSynth/fluidsynth/wiki/BuildingWithCMake#common-tips-for-compiling-from-source) to compile from source. Basically it is:

		cd fluidsynth-x.y.z/
		mkdir build
		cd build
		cmake ..
		make install

While doing cmake .. you may get an error saying that glib-2.0 and gthread-2.0 are not intalled. In this case, you need to do an extra step before cmake .. :

		sudo apt install libgtk2.0-dev
		cmake ..

If you get an error because you don't have sufficient priviledges to do make install then use sudo:

		sudo make install

2. Create a synthi directory as well as songs and soudfonts under /home/pi  

		mkdir synthi
		mkdir songs
		mkdir soundfonts

****songs**** directory will hold your midi songs. ****soundfonts**** directory will hold your soundfonts.        
In order for syntwo to work, you need AT LEAST to have 1 midi file in songs directory, called 00*, and 1 sf2 file in soundfonts directory, called 00*.    

3. Copy the file to your /home/pi folder
* synthiboocli.sh

4. Copy the files to your synthi folder:
* synthi.a
* synthi.sh
* synthi.cfg

5. Define crontab to automatically run synthiboocli.sh at each boot  

		crontab -e

then add the following line at the end of the crontab table:  

	@reboot sh /home/pi/synthiboocli.sh  

remember to save (ctrl-O) and exit (ctrl-X).  
In case you have installed boocli previously, remember to also remove the below line (as it is not valid anymore) :

	@reboot sh /home/pi/boocli/boocli.sh  


6. Just to make sure you did not mess with crontab, check what you have done  

		crontab -l

your line should be there.  

## Changing synthiboocli.sh parameters to match your soundcard
boocli.sh is launched at startup, and runs jackd2, a2jmidid and boocli.  
But you need to configure jackd2 so it matches your hardware (your soundcard!).  
Type:  

	aplay -l

then, from the list, locate your soundcard and note the number associated to it. In my case, this is #1:  

	card 1: io2 [io|2], device 0: USB Audio [USB Audio]


note you can also use the below. It will also give list of audio devices:

	cat /proc/asound/cards


edit synthiboocli.sh to match your soundcard:  

	cd /home/pi  
	nano synthiboocli.sh

focus on the line:  
   
	jackd --realtime --realtime-priority 70 --port-max 30 --silent -d alsa --device hw:1 --nperiods 3 --rate 48000 --period 128 &  

You can change the following to match your own setup:  
* **--port-max 30**: I have limited the number of jack ports to 30 to save memory. Increase if you require more ports.  
* **--device hw:1**: instead of 1, put the card number retrieved from the `aplay -l`; you can also put your hardware's name here, such as: hw:io2
* **--rate 48000**: sample rate; if sound is lagging, reduce to 24000
* **--period 128**: this value is the number of samples (or frames) per Jack callback. could be 16, 32, 64, 128, 256, 512, 1024, 2048, 4096. The lower it is, the better it is, as latency will be low. But if the value is too low, this will require too much hardware performance and might create XRUNs (leading to audible cracks in your loops). 64 works fine on my RPI 4B (with graphic UI and 64-bit PI OS), and my headless RPI 3B is set to 128: while 64 is enough for boocli alone, boocli+synthi create more XRUNs so 128 is a good value for 64-bit PI OS.  



The issue with the above is that audio hardware device number changes at each boot, making the audio soundcard not recognized at times. To avoid this, you can use hardware name instead of hardware number (retrieved from the `aplay -l`) for the `--device hw:` option. Below is an example with my io2 soundcard; this works all the time:  
   
	jackd --realtime --realtime-priority 70 --port-max 30 --silent -d alsa --device hw:io2 --nperiods 3 --rate 48000 --period 128 &  


I would recommend not to change the other parameters (other than the ones above).  
Once this is done, you can reboot your headless PI, everything should work fine... but you may require editing synthiboocli.cfg to match your midi devices; please see next section.  
  
	sudo reboot now


## Non-headless installation
Of course, if you don't want an headless install, boocli and synthi work fine as well.  
On my side, I have configured qjackctl so a2jmidid is launched automatically.  
I won't go into details on the installation / configuration, I am just sharing my qjackctl setup and graph (assuming qjackctl and boocli are running; note that boocli should be started after qjackctl).  

![](https://github.com/denybear/synthi/blob/main/pictures/Picture4.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture23.png)
![](https://github.com/denybear/boocli/blob/main/pictures/picture24.png)

