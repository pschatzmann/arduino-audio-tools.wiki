You can also use the more generic [FormatConverterStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_format_converter_stream.html) which also supports the change of the 
- bits_per_sample
- number of channels
This class is supporting both: the conversion on the input and on the output side. 

```C++
#include "AudioTools.h"

uint16_t sample_rate=44100;
AudioInfo from(44100, 2, 32);                                           
AudioInfo to(44100, 2, 16);                                           
SineWaveGenerator<int16_t> sine_wave(32000);                         // subclass of SoundGenerator with max amplitude of 32000
FormatConverterStream in_stream(sine_wave);                  // Stream generated from sine wave
CsvStream<int16_t> out(Serial, to_channels);                         // Output to Serial
ChannelFormatConverterStreamT<int16_t> conv(out);
StreamCopy copier(conv, in_stream);                                  // copies sound to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  sine_wave.begin(from_channels, sample_rate, N_B4);
  conv.begin(from, to);
  in_stream.begin();

  out.begin();
}

void loop(){
    copier.copy();
}
```
