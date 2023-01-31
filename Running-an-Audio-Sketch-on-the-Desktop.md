Sometimes it is just to tedious to deploy and test a sketch on a Microcontroller - specially when you don't have all the wires of your hardware connected or expect to run thru many validation cycles.
  
This project can also be used to output the sound on Linux, Windows and OS/X.

You just need to provide an Arduino Sketch together with this [CMakeLists.txt](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-desktop/generator/CMakeLists.txt) file. Just replace the example generator.ino with your sketch file in the add_executable line.

In your sketch you can use the [PortAudioStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_port_audio_stream.html) class which uses [PortAudio](http://www.portaudio.com/) to input or output audio. 

Alternatively you can also use the LinuxStdio Stream class to input or output data (in Linux or OS/X) togheter with pipes: e.g. ```./generator | aplay -f cd``` is playing the output of the generator with the help of the aplay command.

The CMakeLists.txt file automatically downloads all dependencies (including the arduino-audio-tools project). 

You can build the executable with:
```
mkdir build
cd build
cmake ..
make
```

A full example can be found in the [examples-desktop directory](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop).

If you intend to debug, please use  ```cmake -DCMAKE_BUILD_TYPE=Debug ..``` instead.
