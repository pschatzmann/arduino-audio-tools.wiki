### Optional Libraries

Dependent on the example you might need to install some of the following libraries:

- [Many Codec Libraries](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio) which are described in the Wiki
- Communication
  - [ESP32-A2DP Library](https://github.com/pschatzmann/ESP32-A2DP) to support A2DP Bluetooth Audio (for the ESP32 only!)
  - [TinyFTPClient](https://github.com/pschatzmann/TinyFTPClient) to play Audio from an FTP Server
  - [arduino-snapclient](https://github.com/pschatzmann/arduino-snapclient) to play Audio from a Snapcast Server
- Audio Boards
  - [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver) Support for __many audio boards and audio chips__ (AudioKit, Lyrat, ES8388, WM8960 etc)
  - [arduino-vs1053](https://github.com/pschatzmann/arduino-vs1053) Support for __VS1053 audio modules__
  - Obsolete
      - [arduino-wm8960](https://github.com/pschatzmann/arduino-wm8960) Support for __WM8960 audio modules__
      - [arduino-audiokit](https://github.com/pschatzmann/arduino-audiokit) Support for the __ESP32 AudioKit__ and audio chips (ES8388, A1S, etc) 
- MIDI
  - [arduino-midi](https://github.com/pschatzmann/arduino-midi) A simple __MIDI__ message parser and generator
  - [arduino-midi-fileparser](https://github.com/pschatzmann/arduino-midi-fileparser) A simple __MIDI__ file parser 

- I2S Libraries
  - [rp2040-i2s](https://github.com/pschatzmann/rp2040-i2s) I2S library for MBED RP2040
  - [stm32f411-i2s](https://github.com/pschatzmann/stm32f411-i2s) I2S library for the stm32f411
- Audio DSP Libraries
  - [arduino-stk](https://github.com/pschatzmann/Arduino-STK) Synthesis ToolKit in C++ (STK) 
  - [Maximilian](https://github.com/pschatzmann/Maximilian) cross-platform and multi-target audio synthesis and signal processing library
  - [Mozzi](https://github.com/pschatzmann/Mozzi) A sound synthesis library for Arduino
- Fast Fourier Transform
  - [KissFFT](https://github.com/pschatzmann/kissfft) Fast Fourier Transform FFT Library
  - [esp32-fft](https://github.com/pschatzmann/esp32-fft) Another FFT library (not only for the ESP32)
- Text To Speech
  - [SAM](https://github.com/pschatzmann/arduino-SAM) A Text to Speech Engine
  - [TTS](https://github.com/pschatzmann/TTS) A Text to Speech Engine
  - [flite](https://github.com/pschatzmann/arduino-flite) A Text to Speech Engine
  - [simple-tts](https://github.com/pschatzmann/arduino-simple-tts) A Simple TTS engine using prerecorded audio (e.g. to implement Talking Clock, Talking Numbers)
  - [espeak-ng](https://github.com/pschatzmann/arduino-espeak-ng) eSpeak NG is an open source speech synthesizer that supports more than hundred languages.
- Infrastructure
  - [SdFat Library](https://github.com/greiman/SdFat) to read and write files supporting SD cards with FAT16/FAT32 and exFAT
  - [freertos-addons](https://github.com/pschatzmann/arduino-freertos-addons) elegant C++ API for FreeRTOS
  - [TinyHttp](https://github.com/pschatzmann/TinyHttp) a http server that also supports audio for multiple users
  - [TinyFTPClient](https://github.com/pschatzmann/TinyFTPClient) A platform independent FTP client 
  - [arduino-snapclient](https://github.com/pschatzmann/arduino-snapclient) An Arduino client for Snapcast
- Synthesizer
  - [YM2413](https://github.com/pschatzmann/MD_YM2413) a great API for the YM2413 paired with a not so great simulator
  - [Commodore 64 SID](https://github.com/pschatzmann/SIDPlayer) A SID emulator driven by the SIDStream or SIDPlayer classes
- Machine Learning
  - [Tensorflow Lite](https://github.com/pschatzmann/tflite-micro-arduino-examples) Machine Learning for Arduino 

Please note that this list does not show the supported libraries that are already part of the Arduino implementation: e.g. SD Library, Cmsis, Espressif DSP Library etc.
