# picovation
The goal of picovation is very simple: it allows Raspberry Pico to send MIDI commands to a groovebox at each press of a foot switch (or any button).   
This project heavily relies on [rpicomidi](https://github.com/rppicomidi) work, and in particular on its [MIDI host driver for tinyUSB](https://github.com/rppicomidi/usb_midi_host) which allows raspberry pico to become a USB MIDI host.   


## The problem
If you are a guitar, bass, drum etc player and you use a Novation Circuit groovebox to provide rhythm and synths while playing, you cannot use your hands to operate the groovebox.   
Further, when playing with a groovebox in a band, and in particular with a drummer, it is very difficult to adapt groovebox rhythm to the one of the band. Indeed, groovebox provides a very straight rhythm, while a drummer is not that precise. After a couple of minutes, groovebox and band end up in total desynchronisation.


## The solution
picovation is a foot pedal connected to the Novation Circuit groovebox allowing to control it with your foot instead of hands.   
In addition, picovation provides a 'tap tempo' functionality allowing to send midi-clock information to the groovebox so it stays in sync with the beat set by the drummer (which could be fluctuating).   

Picovanion is made of a Raspberry PI Pico and foot switches, and communicates as a MIDI USB host to groovebox.   
For this to work, your groovebox shall accept midi-clock IN information; it works well on my Novation Circuit for instance.