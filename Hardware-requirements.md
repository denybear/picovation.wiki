# Overview
For this project, you need:
* a raspberry pico
* a Novation Circuit groovebox allowing MIDI CLOCK in signal; with USB Midi plug
* 5 foot switches

# Electronics
Electronic diagram is very easy.  
## Block diagram
![](https://github.com/denybear/picovation/blob/main/pictures/Picture1.png)
![](https://github.com/denybear/picovation/blob/main/pictures/Picture2.png)

## Breadboard
* Switches are connected to GP11 (previous session), 12 (continue), 13 (tap tempo), 14 (play/stop) and 15 (next session)
* Power is 5V, 500mA-1A (connected to VBUS - GND)  

Note that electronics is based on "pull-up" of switch GPIO pin, ie. when the switch is not active (that is open), GPIO is considered as UP. When switch is active, GPIO pin is brought DOWN by connecting to the ground via the closed switch. 

This design avoids sending voltage to pico GPIO pins, saving extra resistors (which would be required to limit current in case we would input voltage to pico pins).   

![](https://github.com/denybear/picovation/blob/main/pictures/Picture3.png)

## Finished product
To make it easier to use:
* I created a wooden casing, containing PI pico board, the 5 foot switches, as well as a 5V power bank allowing to power PI pico without any external chord/power. This is the kind of power bank you can buy to charge mobile phones.
* Power bank is soldered to pico's VBUS and GND.
* PICO micro-USB plug is available from the outside, and can be connected to Novation Circuit groovebox MIDI USB input plug (via micro-USB male to USB type A female cable, then USB type A male to USB type B male cable).

My finished project actually looks like this:   
![](https://github.com/denybear/picovation/blob/main/pictures/Picture5.png)
![](https://github.com/denybear/picovation/blob/main/pictures/Picture6.png)
![](https://github.com/denybear/picovation/blob/main/pictures/Picture7.png)
![](https://github.com/denybear/picovation/blob/main/pictures/Picture8.png)   
