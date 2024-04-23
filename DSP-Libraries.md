
I have integrated quite a few powerful DSP libraries into my AudioTools:

## STK
The [Synthesis ToolKit in C++ (STK)](https://ccrma.stanford.edu/software/stk/) is a set of open source audio signal processing and algorithmic synthesis classes written in the C++ programming language. 
- [streams-stk_sine-audiokit](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-stk/streams-stk_sine-audiokit/streams-stk_sine-audiokit.ino) Example using the STK sine generator
- [streams-stk-audiokit](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-stk/streams-stk-audiokit/streams-stk-audiokit.ino) Using one of the many Instruments
- [streams-stk_loop-audiokit](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-stk/streams-stk_loop-audiokit/streams-stk_loop-audiokit.ino) Playing recorded audio from memory
- [streams-stk-desktop](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-stk/streams-stk-desktop) You can build and run an STK Arduino Sketch on the Desktop
- [streams-stk_synth-audiokit](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-stk/streams-stk_synth-audiokit/streams-stk_synth-audiokit.ino) Build your own Synthesizer
- [...](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-stk)

## Maximilian DSP
[Maximilian](https://github.com/pschatzmann/Maximilian) is a cross-platform and multi-target __audio synthesis and signal processing library__. 

The [examples be found here](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-maximilian)

## Faust DSP
[Faust](https://faust.grame.fr/) (Functional Audio Stream) is a functional programming language for sound synthesis and audio processing with a strong focus on the design of synthesizers, musical instruments, audio effects, etc. Faust targets high-performance signal processing applications and audio plug-ins for a variety of platforms and standards. 
I am providing some __examples__ that demonstrate how to use Faust 
- to [generate a signal](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-faust/streams-faust_noise-i2s) 
- to [generate a signal using PSRAM](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-faust/streams-faust_flute-i2s) 
- to [processes an input signal](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-faust/streams-generator-faust-i2s) 
- to [processes an input signal - Guitarix ](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-faust/streams-i2s-faust_guitarix-i2s) 
- [...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-faust)

## Mozzi
[Mozzi](https://sensorium.github.io/Mozzi/) is a integer based DSP library which works even with slow, low end microcontrollers. I am providing an Arduino Stream based API, so that you can read out the generated audio as stream of int16_t data.
- [Mozzi Example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-dsp/examples-mozzi/control_gain/control_gain.ino)
- [...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-dsp/examples-mozzi)

