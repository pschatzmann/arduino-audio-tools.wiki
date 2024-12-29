There are different mechanisms to output sound with __Microcontrollers__:

## Audio Sinks

The stream of PCM audio data can be copied to an audio sink in order to render the sound to a output device:

- __I2S__: The __best quality__ can be achieved with the help of I2S and an [external DAC](https://github.com/pschatzmann/arduino-audio-tools/wiki/External-DAC).  I2S is as digital protocol which is supporting 2 channels only. You can then e.g. connect the analog output of the DAC to your Stereo HIFI Amplifier. . You can use I2S with the [I2SStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_stream.html) class. (See [example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3_short-i2s))
- __I2S with an Audio Chip__: Some I2S Audio chips need to be [configured](https://github.com/pschatzmann/arduino-audio-tools/wiki/Audio-Boards) dynamically to work. The [I2SCodecStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_codec_stream.html) or [AudioBoardStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_board_stream.html) classes are used for this scenario.
- __TDM__: [TDM](https://github.com/pschatzmann/arduino-audio-tools/wiki/External-TDS-DACs) is similar to I2S with the difference that it supports more then 2 channels. 
- __SPDIF__: If your audio equipment provides a digital input via SPDIF or Toslink you can feed the digital signal directly. You will need a [corresponding connector](http://www.hy1688.com.tw/SWITCH/DC%20JACK%20HOME/Optical_File/DLT1150A.pdf) however. Use the [SPDIFStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_s_p_d_i_f_stream.html):(See [example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-generator-spdif))
- __Analog/PCM__: Some processors are providing an analog output, this is usually an easy and good approach: The number of pins (and herewith output channels) however is usually very limited. ([example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3-analog)). This is currently only supported for regular ESP32 using the [AnalogAudioStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_analog_audio_stream.html)
- __PDM__: Pulse Density Modulation is an alternative way to "simulate" an analog output. Since the newer ESP32 chips do not provide an Analog output via I2S this is the perfect replacement. On the ESP32 you can use PDM with the [I2SStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_stream.html) class, by setting PDM to the signal_type in the [configuration](https://pschatzmann.github.io/arduino-audio-tools/namespaceaudio__tools.html#a1d3846b210a1698eaf7cdb7258fcc3e1).  
- __R-2R__: You can build your own DAC with some simple [resistors](https://www.electronics-tutorials.ws/combination/r-2r-dac.html). The DAC is driven by n-digital pins: so with e.g. 4 pins you get a 4bit DAC. This functionality is provided by the [R2ROutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_r2_r_output.html) class. ([example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-stream/streams-generator-r2r/streams-generator-r2r.ino))
- __PWM__: The last possibility is to simulate an analog output with the help of PWM by using a frequency which is beyond the audible range of 20 KHz. This method is supported by all processors and usually supports a bigger number of output pins. In terms of audio quality this is usually the worst option and it is recommended to use a low pass filter to transform the digital signal into an analog one. This functionality is provided by the [PWMAudioOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_p_w_m_audio_output.html) ([example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3-pwm))
- You can use any other Arduino Stream as output: e.g. Serial, File

__Output Devices__

The analog or pwm output is not powerful enough to drive any speakers, but it is sufficient for some 
- Earphones

![Earphones](https://pschatzmann.github.io/Resources/img/earphones.jpg)

- Piezo Electric Elements

![Piezo Element](https://pschatzmann.github.io/Resources/img/piezo.jpeg)

- Speakers

In order to drive some speakers you will need an Audio Amplifier Module (e.g. a class D Audio Amplifier)

If you do do have an amplifier at hand you could try to use a simple [motor controller](https://www.pschatzmann.ch/home/2021/10/09/driving-speakers-with-a-hw-627-motor-controller/) or build your own amplifier using some MOSFETs.

## Audio Sources

Here are the most important classes, that can be used for reading audio data

- __I2SStream__: Reading the data from a DAC or Microphone that has an I2S interface
- __AnalogAudioStream__: Reading analog data.
- __URLStream__: Reading the data from the internet
- __File__: Reading the data from a file

The complete list of the supported Input/Output classes can be found in the [class documentation](https://pschatzmann.github.io/arduino-audio-tools/group__io.html).
