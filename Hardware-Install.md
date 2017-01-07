First I want to say i'm still relatively new to the world of electornics and when I took pictures of this project I took it on my phone because I wasn't sure if I'd make a tutorial. When I first took up this project I new from the start that it was **experimental** and in making this tutorial I did it in different increments so bare with me.

**Raspi Header Pinout***

![pins](http://elinux.org/images/8/80/Pi-GPIO-header-26-sm.png)

###Networking
This is probably the quickest and easiest part as we will be using a pi zero hack known as the [piggy back wifi hack](https://hackaday.com/2015/11/28/first-raspberry-pi-zero-hack-piggy-back-wifi/). It's a hack that'll allow our pi zero to have internet plus bluetooth connectivity. I created two rails so that I could distribute power throughout the device. Grab the usb+bluetooth dongle and solder as so. It should look something like this:

![piggy_back_wifi](https://hackadaycom.files.wordpress.com/2015/11/raspi_edimax_hack_2-1.jpg?w=800)
![wifi_01](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/wifi_01.jpg)
![wifi_02](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/wifi_02.jpg)

**The driver installation is handled in the software portion of this guide** [Edimax EW-7611ULB](https://edimax.freshdesk.com/support/solutions/articles/14000047172-how-to-install-ew-7611ulb-adapter-on-raspberry-pi)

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

Take your speaker and head phone jack and solder it as so. Bottom right is ground, left positive, and top is positive.

![audio_02](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/audio_02.jpg)
![audio_03](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/audio_03.jpg)

After completing this step highly recommend testing out the to see if everything is working fine. This is not my implementation, but here's a good version to show you how to due it. Also taken from the Game Boy Zero guide posted by sudomod link to that is at the top of the page.

![test_audio](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/test_audio02.jpg)

Now time to connect it to the pi. Solder wires to **GPIO #18 (PWMO)** and **Ground**. GPIO #18 is pin 12 or the 6th pin down on the right side according to this [pinout](https://pinout.xyz/#) and Ground is the 3rd pin down on the right side. Solder wire for GPIO #18 into the input pin of the low pass filter and ground to ground. Then take the input postive wire that's already on the audio amplifier board and solder it into the output of the low pass filter. Take the input negative wire and solder it to ground. As so:

![lowpass_04](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/low_pass04.jpg)

**TEST**
Be sure before pluging in your Rasbian image that you add this line ```dtoverlay=pwm-2chan,pin=18,func=2,pin2=13,func2=4``` to the ```/boot/config.txt``` file. This enables GPIO #18. 

![test_audio_02](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/test_audio.jpg)

###Screen
Layout for the screen

|  RasPi Header  | Adafruit 1.44" tft |
| -------------- |:------------------:|
|      5v        |        vin         |
|     Gnd        |        Gnd         |
| GPIO 11 (SCLK) |        SCK         |
| GPIO 10 (MOSI) |        MOSI        |
| GPIO 8 (CE0) * |      TFT_CS        |
|   GPIO 25 **   |       RESET        |
|   GPIO 24 **   |       D/C          |

![screen_01](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/screen_01.jpg)
![screen_02](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/screen_02.jpg)

###Power
Like I said in the parts section of this repo wiki, I bought the wrong power boost board. This board works fine, but doesn't recharge the lipoly battery. If you solder wires into these pins doesn't matter what adafruit power boost board you buy it'll do the same thing. To turn the device on and off you'll need to connected the **gnd** and **en** (enabler) pins to a power switch. Get one that's 0.5A. Connect positive and ground pins in front to the power of ground rails. Plug in the Battery!!!

![power_01](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/power_01.jpg)

I desoldered my power boost board becuase I need to replace it with one that'll charge the lipoly battery, but it'll work just fine :)...

##Test Screen
WORKS!!!!
![Screen](https://github.com/EasyIP2023/pizero-google-glass/blob/master/pics/hardware/finished.jpg)