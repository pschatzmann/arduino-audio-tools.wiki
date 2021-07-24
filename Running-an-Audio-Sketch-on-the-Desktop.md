Sometimes it is just to tedious to deploy and test a sketch on a Microcontroller - specially when you don't have all the wires of your hardware connected or expect to run thru many validation cycles.
  
This project can also be used to output the sound on Linux, Windows and OS/X.

You just need to provide an Arduino Sketch as cpp file together with this [CMakeLists.txt](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples-desktop/generator/CMakeLists.txt) example file. Just replace the example generator.cpp with your cpp file in the add_executable line.


It automatically downloads all dependencies (including the arduino-audio-tools project). 

You can build the executable with:
```
mkdir build
cd build
cmake ..
make
```

A full example can be found in the [examples-desktop directory](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples-desktop/generator).
