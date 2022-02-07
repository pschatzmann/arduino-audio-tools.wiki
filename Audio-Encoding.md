The encoding of pcm data to a different format is also done with the help of the EncodedAudioStream class. The only difference (to the decoding examples) is that we pass an Encoder as argument. 

Here is the related Arduino sketch:
```
#include "Arduino.h"
#include "AudioTools.h"
uint16_t sample_rate=44100;
uint8_t channels = 2;                                             // The stream will have 2 channels 
NoiseGenerator<int16_t> noise(32000);                             // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> in_stream(noise);                   // Stream generated from sine wave
I2SStream i2s;                                                    // final output
EncodedAudioStream out(&i2s, new WAVEncoder());                   // encode as wav file
StreamCopy copier(out, in_stream);                                // copies sound to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  auto cfg = noise.defaultConfig();
  cfg.sample_rate = sample_rate;
  cfg.channels = channels;
  cfg.bits_per_sample = 16;
  noise.begin(cfg);

  in_stream.begin();

  auto cfg_i2s = i2s.defaultConfig(TX_MODE);
  cfg_i2s.sample_rate = sample_rate;
  cfg_i2s.channels = channels;
  cfg_i2s.bits_per_sample = 16;
  i2s.begin(cfg_i2s);

  out.begin();
}

void loop(){
    copier.copy();  
}
```

