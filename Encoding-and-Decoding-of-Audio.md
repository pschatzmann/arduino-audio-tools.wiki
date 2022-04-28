## Decoding 

The API for decoding Audio should be also quite intuitive. Here is an example which decodes a WAV file and prints the result to the Serial monitor as CSV using the [EncodedAudioStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_encoded_audio_stream.html) class:

```
MemoryStream wav(knghtsng_wav, knghtsng_wav_len); // Audio data in flash
CsvStream<int16_t> out(Serial);  // final output to CSV stream 
EncodedAudioStream dec(out, new MP3DecoderMini()); // Decoder stream
StreamCopy copier(dec, wav);    // copy in to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  
  dec.setNotifyAudioChange(out);
  dec.begin();
  wav.begin();
}

void loop(){
  if (wav) {
    copier.copy();
  } else {
    auto info = dec.decoder().audioInfo();
    LOGI("The audio rate from the wav file is %d", info.sample_rate);
    LOGI("The channels from the wav file is %d", info.channels);
    stop();
  }
} 
```
The EncodedAudioStream class is used a copy source. With the command ```dec.setNotifyAudioChange(out);``` we make sure that audio information is updated in the target from the information contained in the wav file.

The full source code can be found in the [examples directory](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/streams-memory_wav-serial)

## Compressed Audio 

Unfortunately the available memory on Microcontrollers is quite restricted and we do not get very far by storing a (uncompressed) WAV file e.g. in program/flesh memory, so I started to look into __compressed audio formats__.

On the desktop we can use the [FFmpeg project](https://www.ffmpeg.org/) which comes with a rich set of functionality. Unfortunately the situation is much more fragmented for Microcontrollers.

I started to collect the relevant libraries and in order to make things simple to use I also added __a simple C++ API__ on top of the available libraries:

- [libhelix](https://github.com/pschatzmann/arduino-libhelix) A __MP3 and AAC Decoder__ from Realnetworks
- [fdk-aac](https://github.com/pschatzmann/arduino-fdk-aac) A __AAC Encoder and Decoder__ from the Frauenhofer Institute
- [libmad](https://github.com/pschatzmann/arduino-libmad) A open source __MP3 Decoder__ from Underbit
- [liblame](https://github.com/pschatzmann/arduino-liblame) A open source __MP3 Encoder__ uing [LAME](https://lame.sourceforge.io/about.php)

All these projects can be used as __Arduino Libraries__, but they compile and work also __outside of Arduino with the help of cmake__.

I am also providing an integration into my [Arduino Audio Tools](https://github.com/pschatzmann/arduino-audio-tools) where you can use these libraries with the [EncodedAudioStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_encoded_audio_stream.html) class:

```
#include "Arduino.h"
#include "AudioTools.h"
#include "AudioCodecs/CodecMP3Helix.h"
#include "BabyElephantWalk60_mp3.h"

using namespace audio_tools;  

MemoryStream mp3(BabyElephantWalk60_mp3, BabyElephantWalk60_mp3_len); // MP3 data source
I2SStream i2s; // final output of decoded stream
EncodedAudioStream dec(new i2s, new MP3DecoderHelix()); // Decoding stream
StreamCopy copier(dec, mp3); // copy in to out

void setup(){
  Serial.begin(115200);

  dec.setNotifyAudioChange(i2s);
  dec.begin();

  i2s.begin();
}

void loop(){
  if (mp3) {
    copier.copy();
  } 
}

```
## Volume Control
[see Volume Control](https://github.com/pschatzmann/arduino-audio-tools/wiki/Volume-Control)

# Encoding

The encoding of audio data to a different format is also done with the help of the [EncodedAudioStream class](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_encoded_audio_stream.html). The only difference (to the decoding examples) is that we pass an [Encoder](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_audio_encoder.html) as argument. 

Here is the related Arduino sketch:
```
#include "AudioTools.h"
#include "SdFat.h"

uint16_t sample_rate = 44100;
uint8_t channels = 2;                                             // The stream will have 2 channels 
NoiseGenerator<int16_t> noise(32000);                             // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> in_stream(noise);                   // Stream generated from sine wave
SdFat SD;
File audioFile;                                                   // final output stream
EncodedAudioStream out_stream(&audioFile, new WAVEncoder());             // encode as wav file
StreamCopy copier(out_stream, in_stream);                                // copies sound to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  auto cfg = noise.defaultConfig();
  cfg.sample_rate = sample_rate;
  cfg.channels = channels;
  cfg.bits_per_sample = 16;
  noise.begin(cfg);
  in_stream.begin();

  // we need to provide the audio information to the encoder
  out_stream.begin(cfg);
  // open the output file
  SD.begin(SdSpiConfig(PIN_CS, DEDICATED_SPI, SD_SCK_MHZ(2)));
  audioFile = SD.open("/test/002.wav", O_WRITE | O_CREAT);
}

void loop(){
    copier.copy();  
}
```
We create an input stream which is based on some sound generator. In the out_stream we indicate the final output stream (which is a file in the example) and the encoder that is used when the data is written.

# Supported Codecs

Project  | Class           | Include                     |
---------|-----------------|-----------------------------|
[libhelix](https://github.com/pschatzmann/arduino-libhelix) | AACDecoderHelix | AudioCodecs/CodecAACHelix.h |
[fdk-aac](https://github.com/pschatzmann/arduino-fdk-aac)  | AACDecoderFDK   | AudioCodecs/CodecAACFDK.h   |
[libhelix](https://github.com/pschatzmann/arduino-libhelix) | MP3DecoderHelix | AudioCodecs/CodecMP3Helix.h |
[libmad](https://github.com/pschatzmann/arduino-libmad)   | MP3DecoderMAD   | AudioCodecs/CodecMP3MAD.h   |


