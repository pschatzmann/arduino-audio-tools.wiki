# ESP32-A1S Based Audio Boards
There are several __ESP32-A1S__ based Audio Boards: The AI-Thinker AudioKit is a popular example, the Espressif LyraT is another. 
The big advantage is that you don't need to bother about the wiring and you can just use the built in SD drive, microphone and amplifier.

<img src="https://pschatzmann.github.io/Resources/img/audio-toolkit.png" alt="Audio Kit" />

The AudioKitStream class can be used both as audio source and audio sink. This project provides many [examples for the AudioKit](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit).

__Dependencies:__ Details how to install the related low level library can be found in the [arduino-audiokit project](https://github.com/pschatzmann/arduino-audiokit) 

# VS1053 Audio Codec Modules

Not all Microcontrollers support I2S and many do not have enough memory or speed to do audio decoding. In this case you can use a __VS1053__ based module which can __decode Ogg Vorbis, MP3, AAC, WMA, FLAC and MIDI Audio__. The boards are using SPI and most boards provide also a built in SD drive.

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/08/vs1053.jpg" alt="VS1053 Board" />

The __VS1053Stream__ class can be used as audio sink and you can use any SD library to access the audio files.

Here are [some examples](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-vs1053).

__Dependencies:__ Details how to install the related low level library can be found in the [arduino-vs1053 project](https://github.com/pschatzmann/arduino-vs1053.git) 


