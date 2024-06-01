All examples follow the following naming convention: "scenario type"-"source"-"destination". For the scenario types we might have __base__ (using basic api functionality), __stream__ for examples using Streams and __test__ for the test cases. 

For the __source__ we currently have __adc__ for analog input devices like analog microphones, __i2s__ for digital input devices (e.g. digital microphones), __file__ for SD files and __a2dp__ for input from Bluetooth A2DP (e.g. from a Mobile Phone).

For the __destination__ we use __dac__ for analog output (e.g. to an amplifier), __i2s__ for digital output devices (e.g. an external DAC), __file__ for SD files and __a2dp__ for output to Bluetooth A2DP (e.g. a Bluetooth Speaker).


Here is the list of examples:

Here are a couple of simple test sketches to demo different output destinations:

- [streams-generator-serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-generator-serial) Displaying generated sound on the Serial Plotter
- [streams-generator-i2s](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-generator-i2s) Output of generated sound on external DAC via I2S
- [streams-generator-analog](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-generator-analog) Output of generated sound on ESP32 internal DAC via I2S
- [streams-generator-pwm](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-generator-pwm) Output of generated sound with PWM
- [streams-adc-serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-adc-serial) Displaying input from analog microphone on the Serial Plotter
- [streams-memory_wav-serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_wav-serial) Decoding of WAV from Flash memory and display on the Serial Plotter

And some more useful examples:
- [streams-sd_mp3-i2s](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-sd_mp3-i2s) - Playing an mp3 file from a SD disk and output to external DAC via I2S
- [streams-memory_raw-i2s](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_raw-i2s) - Play music form Flash Memory via I2S to External DAC
- [streams-memory_mp3-metadata](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3-metadata) Decoding Metadata from a MP3 file
- [...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream)

These are just a few examples, but you can combine any Input Stream with any Output Stream as you like...

#### Listening to the Result with a Webbrowser

I am also providing a simple (single user) webserver which can render the audio data as wav result. 
Here are some examples:


#### The AI Thinker Audio Kit and other Audio Boards

With most of the examples above you needed to make sure that you connect the right pins to the corresponding modules. If you use a Audio Kit which comes with all microphones, DACs and ADCs included, things get quite easy. Here are a couple of examples:
- [player-url_icy-audiokit](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit/player-url_icy-audiokit) - An Internet MP3 Radio
- [player-sd-audiokit](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit/player-sd-audiokit) - A mp3 file player
- [streams-pins-audiokit](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit/streams-pins-audiokit) - FLITE Text to Speach Engine and Button Support
- [and many more ...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit)

Naturally you can use these examples w/o AudioKit or LyraT board. Just change the output or input to use a I2SStream instead of the AudioKitStream!

#### VS1053 Audio Decoder
If your microcontroller does not support I2S you can use a VS1053 Module. Here are some examples:
- [streams-generator-vs1053](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-vs1053/streams-generator-vs1053)
- [streams-midi_memory-vs1053](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-vs1053/streams-midi_memory-vs1053/streams-midi_memory-vs1053.ino)
- [streams-url_mp3-vs1053](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-vs1053/streams-url_mp3-vs1053)
- [and more ...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-vs1053)

#### Text to Speech TTS

There are quite a [few alternative examples to do Text to Speech](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-tts)

#### Communications

Here you can find [examples](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication) for streaming from the Internet, A2DP, serving Audio via Http etc

- [streams-generator-webserver_wav](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver/streams-generator-webserver_wav) A Webserver which renders some generated sound
- [streams-sam-webserver_wav](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver/streams-sam-webserver_wav) A Webserver which renders the result from the SAM TTS engine
- [streams-tts-webserver_wav](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver/streams-tts-webserver_wav) A Webserver which renders the result from the Arduino TTS engine
- [streams-flite-webserver_wav](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver/streams-flite-webserver_wav) A Webserver which renders the result from the Flite TTS engine
- [streams-effect-webserver_wav.](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver/streams-effect-webserver_wav) A Webserver which Demonstrates the Audio Effects:Boost, Distortion,Fuzz,Tremolo
- [streams-i2s-webserver_wav.](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver/streams-i2s-webserver_wav) Streaming an I2S microphone to the browser
- [...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver)

If you want to be able to support multiple users you can use the [TinyHttp Server]() which can act like any regular Audio Sink:
- [streams-generator-webserverex_wav](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-webserver/streams-generator-webserverex_wav/streams-generator-webserverex_wav.ino)
- [player-sd-webserverex_mp3](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-webserver/streams-generator-webserverex_wav/player-sd-webserverex_mp3.ino)



#### Building an executable for the Desktop

We provide some generic output which will also work on Linux, Windows and OS/X The cmake is downloading all dependencies and builds an executable from the sketch.

- [generator](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop/generator)
- [mp3](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop/mp3)
- [...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-desktop)

#### Basic API

Just some examples using the basic API. Though this continues to work, we recommend that you use the Stream API because it is easier to use. However, the Bluetooth Audio A2DP examples are more efficient than the Stream based examples.

- [base-adc-serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-basic-api/base-adc-serial) - Sample analog sound and write it to Serial
- [base-file_raw-serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-basic-api/base-file_raw-serial) - Read Raw File from SD card to and write it to Serial
- [base-i2s-serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-basic-api/base-i2s-serial) - Sample digital sound and write it to Serial
- [...](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-basic-api)

