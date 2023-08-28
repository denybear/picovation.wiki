# How to use
* Plug your pico to power (I personally use a mobile phone power bank, so I'm not plugged to any power outlet... it is more portable!)
* switch on your Novation Circuit groovebox
* plug USB midi cable to your groovebox and to the USB plug of your pico   

# How does Novation Circuit work?

Novation Circuit groovebox as a strange behaviour when connected to MIDI host (ie. the pico in this case):
* If you press "PLAY/STOP" from the groovebox's keypad, then the groovebox uses its internal clock: in this case, only PREVIOUS and NEXT session buttons work on the foot pedal. The other buttons (foot switches) will have no effect.
* If you press "PLAY/STOP" from the foot pedal, then the groovebox assumes an external clock to be sent: in this case, all the foot switches should work: PREVIOUS, NEXT, CONTINUE/STOP, PLAY/STOP, TAP TEMPO. In this case however

 


When you press play on your groovebox, it will play at a default BPM of 120.
Pressing the switch at every beat will adjust the BPM to the same rhythm.
That's it !!!

# Demo
Video available [on Youtube](https://youtu.be/8qJb-qsBC0I) 

# Options
4 options are provided for time adjustment. Options are activated by pressing the switch on for X seconds at power up.
Basically, hold the switch on and power on your pico device.  

* if you don't hold the switch: standard mode : rhythm is defined by **1 switch press per beat**. Default BPM is 120.
* if you hold the switch for at least 2 sec: compressed mode : The benefit of this mode is to pack more data to your groovebox.  
My groovebox (Novation circuit) provides 4 steps per beat, ie. you can put a bar (in 4/4) in 16 steps. If you want to pack more bars (usually 2 bars) in 16 steps, it means 2 steps per beat, ie. 8 steps per bar, ie. 16 steps for 2 bars.  
You have improved your groovebox capacity by a factor 2! Of course, you have to divide the BPM of your groovebox by 2.  
In compressed mode, default BPM is 60. Rhythm is defined by **1 switch press per beat**.
* if you hold the switch for at least 4 sec: standard bar mode : rhythm is defined by **1 switch press per bar**. Note this mode is experimental and rather inaccurate, so don't expect great results. Default BPM is 120.
* if you hold the switch for at least 6 sec: compressed bar mode : rhythm is defined by **1 switch press per bar** in compressed mode. Note this mode is experimental and rather inaccurate. Default BPM is 60.


