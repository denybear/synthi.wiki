This page explains how to use boocli with a Novation Launchpad Mini as UI device.  
A video demonstration of boocli can be viewed here:  [Youtube boocli demo](https://youtu.be/AFizSj3k2YI)
A video demonstration of synthi alongside boocli can be viewed here: [Youtube synthi demo](https://youtu.be/XQnmwRFOv_U)

# Keypad layout
Key layout of synthi for my Novation Launchpad Mini is shown below.
If you pay attention, you can note that this key layout comes in addition to boocli's key layout. This is absolutely normal as synthi is designed to work alongside boocli!

I have reduced the number of looping tracks supported by boocli from 6 to 4, in order to save 2 rows of pad for synthi. The outcome is below:

There are 2 main zones:  
* synthi: for the first 2 rows
* boocli: last 6 rows. For more information on boocli UI and usage, go to [this page.](https://github.com/denybear/boocli/wiki/How-to-use-boocli)

![](https://github.com/denybear/synthi/blob/main/pictures/Picture1.png)

# 1st row of pads
synthi's first row of pads form a 8-bit number is used to specify the name of the midi file to be played.
The 8-bit number is a binary number that can be very easily converted to an hexadecimal number ([here](https://en.wikipedia.org/wiki/Hexadecimal) to learn more about hex). synthi will load the midi file whose filename starts with the specified hexadecimal number.
8-bit number allow to support upto 255 different midi files (from 00 to FF).
By default, midi filename 00_* is loaded at synthi's startup.

Name selection is done by pressing pads; When pads are lit on, this represents a bit set to 1; when pads are lit off, this represents a 0.

As an example:
* User presses the pads so the pattern is: OFF / ON / ON / OFF | ON / ON / OFF / OFF
* OFF represents 0, ON represents 1 : this forms binary number 0110 1100
* binary number 0110 has hexadecimal value of 6; binary number 1100 has hexadecimal value of C;
* therefore hex number which corresponds to 0110 1100 is 6C
* synthi will load the midi song whose filename starts with **6C**. For example: songs/**6C**_mysong.mid


# 2nd row of pads
synthi's second row of pads is divided in 2 parts:
* left-4 pads form a 4-bit number used to specify the name of the SF2 (soundfont) file to be played.
* right-4 pads are function pads : volume -/+ and BPM -/+

## SF2 soundfont file number
This works similarly as midi file name, except that number for SF2 file is on 4 bit instead of 8 bit. This allows support for 15 different SF2 files (0 to F).
By default, SF2 filename 00_* is loaded at synthi's startup.

As an example:
* User presses the pads so the pattern is: ON / OFF / OFF / ON
* OFF represents 0, ON represents 1 : this forms binary number 1001
* binary number 1001 has hexadecimal value of 9
* therefore hex number which corresponds to 0110 is 09
* synthi will load the SF2 soundfont whose filename starts with **09**. For example: soundfonts/**09**_mysoundfont.sf2


## Volume and BPM pads
On the 2nd row, pads 5-6 are volume -/+ pads; pads 7-8 are BPM -/+ pads. They control midi file volume and rhythm (in BPM, beats per minute).
### Volume -, Volume +
* Volume - and Volume + are available anytime during song play.  
* Volume applies to the whole midi song (no volume setting per midi channel), by default it is 20%.  
* Pressing Volume - decreases volume of 10%. Pressing Volume + increases volume of 10%.  
* When volume is at 100%, Volume + pad is lit. You cannot go above.
* When volume is at 0%, Volume - pad is lit. You cannot go below.
* When volume is at its default value (20%), both Volume - and Volume + pads are slightly lit.


### BPM -, BPM +
* BPM - and BPM + are available anytime during song play.  
* BPM is by default set to the standard BPM of the song.  
* Pressing BPM - decreases BPM of 2 beats per minute. Pressing BPM + increases BPM of 2 beats per minute.  
* When BPM is at its default value (the default BPM of the midi song), both BPM - and BPM + pads are slightly lit.


# Song function pads: midi song PLAY and midi song LOAD
## Load
Once user has set the midi filename and SF2 filename through the dedicated pads, midi and SF2 songs are not actually loaded. User has to press the LOAD button for this.
LOAD button will actually load both files, ie. midi and SF2 soundfont file, so they can be played by synthi. In case one of the files does not exist (wrong filename), then the corresponding file is not loaded.

## Play
* Pressing PLAY starts the playing of the loaded midi file, using the sounds defined in the loaded SF2 soundfont file (pad is lit).
* Pressing PLAY again stops the playing (pad is unlit).
* Pressing PLAY again rewinds the song is replays it, from the beginning (pad is lit again).


# Adding more midi files and soundfont files
## Midi files
Midi files can be added to ./songs directory.  

Midi files shall be named with a unique file number as the 2 first letter of the filename; this file number is in hexadecimal, from 00 to FF. As an example:
* 00_defaultsong.mid
* 01-othersong.mid
* fd othersong.mid
* FEanothersong.mid
* ff_lastsong.mid

Note that caps in the filenumber don't matter; Only the first 2 letters are taken into account; so filenumber can be followed by space ( ), hyphen (-), underscore (_) or anything you like to properly separate the filenumber from actual name.

## Soundfont files
SF2 files can be added to ./soundfonts directory.  

SF2 files shall be named with a unique file number as the 2 first letter of the filename; this file number is in hexadecimal, from 00 to 0F. As an example:
* 00_defaultsoundfont.sf2
* 01-othersoundfont.sf2
* 0a othersoundfont.sf2
* 0Eanothersoundfont.sf2
* 0f_lastsoundfont.sf2

Note that caps in the filenumber don't matter; Only the first 2 letters are taken into account; so filenumber can be followed by space ( ), hyphen (-), underscore (_) or anything you like to properly separate the filenumber from actual name.


