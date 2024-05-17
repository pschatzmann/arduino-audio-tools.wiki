Faust (Functional Audio Stream) is a functional programming language for sound synthesis and audio processing. The core component of Faust is its compiler. It allows to "translate" any Faust digital signal processing (DSP) specification to a wide range of non-domain specific languages such as C++, C, LLVM bit code, WebAssembly, Rust, etc. 

We use __Faust to generate a C++ file__ that we can include in our Arduino sketch.

The following scenarios are supported:

- Faust generates output sound (see the [noise example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-faust/streams-faust_noise-i2s))
- Faust uses input sound to generate the output result (see the [guitarix example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-faust/streams-i2s-faust_guitarix-i2s))


## Using the Online WEB IDE

- Open the [web IDE](https://faustide.grame.fr/) and write or load your Faust Program.
- Click on the __Export__ button (the one with the Truck!)
- In Platform select __source__
- In Architecture select __cplusplus__
- Click on __Compile__
- Clock on __Download__
- Rename the generated cpp file to .h and move it to the Arduino Sketch Directory


## Using Faust Command Line

You can generate the C++ code with the help of the command line.
- Install the Faust Compiler (https://faust.grame.fr/downloads/
- Now you can compile a dsp file into a h file with
```
faust filename.dsp -o filename.h
```

## ESP32 and PSRAM

The RAM of the microcontrollers is limited and Faust sometimes generates code which does not fit into the available RAM. The ESP32 AudioKit and ESP32 WROVER modules have __PSRAM__ that can be used instead. In order to use PSRAM we need to use the Faust memory manager. An example how to do this can be found in [streams-faust_flute_i2s](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-faust/streams-faust_flute-i2s)!

In this case we need to use the -mem option when we compile the sketch to cpp code:

```
faust -mem fluteMIDI.dsp -o fluteMIDI.h
```

Don't forget to activate the PSRAM in the __Arduino Tools menu__ and in the sketch, you need to start the sketch with a
```
#define USE_MEMORY_MANAGER
```
Before the #include statements!

## Examples

[see here](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-faust)
