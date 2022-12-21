# Purpose
This functionality allows to adjust rhythm of the MIDI file, when playing with a live band.  

Indeed, when playing with a live band, rhythm cannot be as straight as what a midi file + fluidsynth provide. In real life, rhythm fluctuates a bit, which makes it difficult for a live band to play with synthi and straight rhythm in the background.  

Purpose of the "beat" button is to adjust rhythm of the song by pressing a button/switch. You can compare this "beat" button to a **"tap tempo"**. Pressing the button at each beat will make the song follow the tap.
When button is untouched, rhythm stays at its current pace. So doing slight tappings at selected times allows synthi file playing to follow a live band and to be used as a backtracking engine.  

# MIDI
The "beat" button is defined in the *.cfg file. checkout for beat in this section of cfg file:  

```
controls  = ({
	voldown	= (0x90, 0x14);
	volup	= (0x90, 0x15);
	bpmdown	= (0x90, 0x16);
	bpmup	= (0x90, 0x17);
	beat    = (0x90, 0x78);
});
```

pad LED controls for beat button are also defined in *.cfg file, but are not implemented at this time.  
In this example, beat button is located on button H of my novation launchpad, at bottom right corner.

# GPIO
## Hardware
The "beat" button can also be connected to raspberry pi via GPIO. Currently defined:  

* Switch is connected to GP26 (and to ground GND on pin 39)
* Optional LED + 220 Ohm resistor is connected to GP19 (and to ground GND on pin 39)  

Note that GPIO number is NOT pin number. To change GPIO number, modify `types.h`, circa line 27.   


Note that electronics is based on "pull-up" of switch GPIO pin, ie. when the switch is not active (that is open), GPIO is considered as UP. When switch is active, GPIO pin is brought DOWN by connecting to the ground via the closed switch. 

This design avoids sending voltage to pico GPIO pins, saving extra resistors (which would be required to limit current in case we would input voltage to pico pins).  

Electronic diagram is as below. PIN 1 of raspi gpio is at top-left, PIN 40 at bottom-right.
This is inspired from my other project [midibeat](https://github.com/denybear/midibeat/wiki/Hardware-requirements).

![](https://github.com/denybear/synthi/blob/main/pictures/synthi%20beat%20button%20gpio.png)

## Software
As GPIO management requires pigpio library/deamon, you might be required to install it:
`sudo apt install pigpio`
