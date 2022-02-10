## Audio Data
Audio data on microcontrollers is usually represented as __stream of signed integers__ that oscillate between 0.  
![Stream](https://pschatzmann.github.io/arduino-audio-tools/resources/serial_plotter.png)


To specify the __format__ of an audio stream we need to know:

- how many bits are used to represent the integer (e.g. 16 bits)
- how many channels are available (e.g. 2 channels with left and right data)
- the sample rate (e.g. 44,1 kHz)

So a typical stream of audio data (with 16 bits and 2 channels) looks as follows :

![Stream](https://pschatzmann.github.io/arduino-audio-tools/resources/audio-layout.jpg)

## Logging

Logging is important to figure out what the program is actually doing. I recommend that you start with the log level __Info__.
```
AudioLogger::instance().begin(Serial, AudioLogger::Info);
```
If you need to see more details you can switch to the log level __Debug__ and after things work you need to switch to __Warning__ to avoid any negative impact on the audio quality.

## Arduino Audio Streams

Both the input and output of audio are handled via Arduino streams. However we should avoid the single byte operations and use the methods which use a block of memory. It is also important, that the __format__ of the input and output stream are matching. You can determine the default setting of a stream by calling the ```defaultConfig()``` method and you start a stream by calling ```begin()``` passing the configuration as argument.

### Generating a Test Tone

Here is a sample sketch that sets up the input from a ```SineWaveGenerator``` and writes the output to a ```CsvStream```.
```
#include "AudioTools.h"

uint16_t sample_rate=44100;
uint8_t channels = 2;                                      // The stream will have 2 channels 
SineWaveGenerator<int16_t> sineWave(32000);                // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> in(sineWave);                // Stream generated from sine wave
CsvStream<int16_t> out(Serial); 

// Arduino Setup
void setup(void) {  
  // Open Serial 
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);

  // Define CSV Output
  auto config = out.defaultConfig();
  config.sample_rate = sample_rate; 
  config.channels = channels;
  config.bits_per_sample = sizeof(int16_t)*8; 
  out.begin(config);

  // Setup sine wave
  sineWave.begin(config, N_B4);
}

```
So far we have set up an audio source and an audio target and all we need to do is to copy the data in the loop.

```
void loop() {
   static buffer[1024];
   size_t read = in.readBytes(1024);
   out.write(buffer, read);
}
```
There is one slight complication however: For some Stream implementations a write might not write out all data and we would need to implement some logic which is re-writing the remainder. To simplify things we can use the ```StreamCopy``` class, which will take care of this:

```
StreamCopy copier(out, sound);                             
void loop() {
  copier.copy();
}
```
The Arduino __Serial Plotter__ is the perfect tool to visualize the result.


### Building your own Sketch

You can build your own sketch by replacing the input and/or the output stream with an alternative implementation. But before you start with any complicated combination I suggest that you test first
- a new input stream together with the CsvStream
- a new output stream together with the GeneratedSoundStream



