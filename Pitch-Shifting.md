I had some [pitch shifting](https://en.wikipedia.org/wiki/Pitch_shift) effect on my to-do list for a long time now and finally managed to provide this in my [Arduino Audio Tools](https://github.com/pschatzmann/arduino-audio-tools) Library.

__Pitch shifting__ is the functionality to change the pitch of an input signal w/o changing the length. If you use a higher pitch you get a Mickey Mouse voice, if you use a lower pitch you create a Hulk voice.

In my first implementation I used the work from [Stephan Bernsee](http://blogs.zynaptiq.com/bernsee/pitch-shifting-using-the-ft/) and implemented an solution which was __based on FFT__. But it was a tremendous failure: the microcontroller was just not fast enough to process the signal, so the sound was breaking up badly!

So I needed another approach: Thats' when I found [YetAnotherElectronicsChannel](https://github.com/YetAnotherElectronicsChannel/STM32_DSP_PitchShift)'s explanation to use a __ring buffer__ instead. 

Though audio waves are varying vastly, they tend to __remain stable__ during a __short period of time__.  So we just need to provide a ring buffer where we can write at constant speed and where we can read the audio data back with variable floating point offsets (= variable speed): The only challenge with this approach, is that we need to implement some special logic when the read pointer is __overrunning__ the write pointer (or vice versa). 

Since a variable pitch ring buffer is key to this approach, I am providing __different implementations__ that we can evaluate below: 

## Arduino Test Sketch

I am just __generating a sine wave__ and __run it thru the pitch conversion__. Here is the Arduino sketch that just prints out a signal. The result can then be __analysed in the Serial Plotter__:

```C++
#include "AudioTools.h"

float pitch_shift = 1.3;
int buffer_size = 1000;
uint16_t sample_rate=44100;
uint8_t channels = 1;                                      // The stream will have 2 channels 
SineWaveGenerator<int16_t> sineWave(32000);                // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> sound(sineWave);             // Stream generated from sine wave
CsvStream<int16_t> out(Serial, 1);                         // Final output to Serial
//use one of VariableSpeedRingBufferSimple, VariableSpeedRingBuffer, VariableSpeedRingBuffer180 
PitchShiftStream<int16_t, VariableSpeedRingBuffer<int16_t>> pitchShift(out);
StreamCopy copier(pitchShift, sound);                       // copies sound to out

// Arduino Setup
void setup(void) {  
  // Open Serial 
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Warning);

  // Define CSV Output
  auto config = out.defaultConfig();
  config.sample_rate = sample_rate; 
  config.channels = channels;
  out.begin(config);

  // configure pitch shift
  auto pcfg = pitchShift.defaultConfig();
  pcfg.copyFrom(config);
  pcfg.pitch_shift = pitch_shift;
  pcfg.buffer_size = buffer_size;
  pitchShift.begin(pcfg);

  // Setup sine wave
  sineWave.begin(channels, sample_rate, N_B4);
  Serial.println("started...");
}

// Arduino loop - copy sound to out 
void loop() {
  copier.copy();
}
```

## VariableSpeedRingBufferSimple

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/11/PITCH-SHIFT-Simple-300x124.png" alt="" width="300" height="124" class="alignnone size-medium wp-image-5157" />

In this implementation I have no special overrunning logic. So we will get quite some unwanted noise.


## VariableSpeedRingBuffer180

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/11/PITCH-SHIFT-180-300x125.png" alt="" width="300" height="125" class="alignnone size-medium wp-image-5156" />

This is the logic taken from YetAnotherElectronicsChannel. The quality is much better, but we still get some strange behaviour.


## VariableSpeedRingBuffer

I tried to implement __my own optimized logic__ which interpolates values and tries to allign the phase when the read pointer overtakes the write pointer.

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/11/PITCH-SHIFT-std-300x132.png" alt="" width="300" height="132" class="alignnone size-medium wp-image-5155" />


I could not find any flaws in my implementation.
