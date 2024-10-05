Sometimes it is just to tedious to deploy and test a sketch on a Microcontroller - specially when you don't have all the wires of your hardware connected or expect to run thru many validation cycles.
  
This project can also be used to output the sound on Linux, Windows and OS/X.

You just need to provide an Arduino Sketch together with this [CMakeLists.txt](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-desktop/generator/CMakeLists.txt) file. Just replace the example generator.ino with your sketch file in the add_executable line.

## Desktop Audio Output

In your sketch you can use the [PortAudioStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_port_audio_stream.html) class which uses [PortAudio](http://www.portaudio.com/) to input or output audio. 

Alternatively you can also use the StdioStream class to input or output data (in Linux or OS/X) together with pipes: e.g. ```./generator | aplay -f cd``` is playing the output of the generator with the help of the aplay command. 

You can also use the header only [MiniAudioStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_mini_audio_stream.html) or the [StdIOStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_stdio_stream.html) which uses the standard output and standard input.

## Build Instructions

The CMakeLists.txt file automatically downloads all dependencies (including the arduino-audio-tools project). 

You can build the executable with:
```
mkdir build
cd build
cmake ..
make
```

## Examples

A full example can be found in the [examples-desktop directory](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop): e.g. [generator](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop/generator)

If you intend to debug, please use  ```cmake -DCMAKE_BUILD_TYPE=Debug ..``` instead.

## Runtime Alternatives

The example above is automatically using the [Arduino-Emulator](https://github.com/pschatzmann/Arduino-Emulator) which pretty much makes the full Arduino functionality available on the desktop as well. 

If you prefer to have a lean implementation w/o the Arduino functionality you can deactivate the Emulator. Here is a [minimum example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop/min-generator) w/o emulator.

## Output Libraries

We support different output libraries:

- [Portaudio](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_port_audio_stream.html)
- [Miniaudio](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_mini_audio_stream.html)

You can also decide not to use any Audio Library and just output the sound data to [Standard Output](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_stdio_stream.html)

## PipeWire
I am using PipeWire under Linux: After installing pipewire I recommend to make sure that we have some additional header files:
```
sudo apt-get install libasound2-dev
sudo apt install libjack-jackd2-dev
```



