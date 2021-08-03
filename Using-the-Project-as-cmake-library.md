This project can be used as cmake library. In addtion I also provide the __PortAudioStream__ class which will work on __Linux__, __Windows__ and __OS/X__. 

Thus all dependencies (Portaudio, an Arduino Emulator and this project) can be downloaded and built with the help of a simple [CMakeLists.txt](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples-desktop/generator/CMakeLists.txt).

I provide an example that can be found in the [examples-desktop/](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples-desktop/generator) directory:

- You just need to provide an Arduino Sketch as cpp file. In our example we use an setup that can be compiled both in Arduino and with cmake:

  - the sketch is provided as ino file
  - the cpp file is including the Arduino.h and the ino file

- To build the example execute

```
mkdir build
cd build
cmake ..
make
```