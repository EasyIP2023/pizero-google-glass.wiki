First I want to say i'm still relatively new to the world of electornics and when I took pictures of this project I took it on my phone because I wasn't sure if I'd make a tutorial. When I first took up this project I new from the start that it was **experimental**. And I did it in different increments so bare with me.

###Audio
Audio output via GPIO is actually fairly easy. I will tell you the software part of it in the [software](https://github.com/EasyIP2023/pizero-google-glass/wiki/Software-Install) section of the guide. Becuase it’s not a good idea to feed the signal directly to the amplifier. We're going to run it through a low-pass filter first. 

* [Game Boy Zero Guide](http://sudomod.com/game-boy-zero-guide-part-5/)
* [adafruit guide](https://learn.adafruit.com/adding-basic-audio-ouput-to-raspberry-pi-zero?view=all)

For this you’ll need two resistors, and two capacitors:
* 10uF electrolytic capacitor
* 33nF or 10nf ceramic capacitor 
* 150 Ohm resistor
* 270 Ohm resistor
* Perf Board

**Simple Low Pass Filter:**

![Audio](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/low_pass03.png)

For those doing mono sound like me for the headphone jack/speaker, you only need to do the bottom half of it. This is my implementation: 

![Low Pass Top](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/low_pass01.jpg)
![Low Pass Bot](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/low_pass02.jpg)

Now take your audio amplifier board and solder it as so:

![audio_01](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/audio_01.jpg)

Take your head phone jack and solder it as so. Bottom right is ground, left positive, and top is positive.

![audio_02](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/audio_02.jpg)