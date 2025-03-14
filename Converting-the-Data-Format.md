I am currently providing quite a few audio processing classes which can be used to [change the audio format](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_reformat_base_stream.html).

You can use the more generic [FormatConverterStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_format_converter_stream.html) to change of the 
- bits_per_sample
- number of channels
- sample_rate

This class is supporting both: the conversion on the input and on the output side. 

## Converting on the Output Side
This is the recommended way and the propagation of changes of the AudioInfo should work automatically in all the cases. 

```C++
#include "AudioTools.h"

SineWaveGenerator<int32_t> sine_wave;                   // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int32_t> in_stream(sine_wave);     // Stream generated from sine wave
CsvOutput<int16_t> out(Serial);                         // Output to Serial
AudioInfo from(44100, 2, 32);                                           
AudioInfo to(44100, 2, 16);                                           
FormatConverterStream conv(out);
StreamCopy copier(conv, in_stream);                     // copies sound to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  sine_wave.begin(from, N_B4);
  in_stream.begin(from);
  conv.begin(from, to);

  out.begin(to);
}

void loop(){
    copier.copy();
}
```

## Converting on the Input Side
Conversion on the input side is less efficient and needs more memory, but sometimes it is just more convenient to use.

```C++
#include "AudioTools.h"

SineWaveGenerator<int32_t> sine_wave;                   // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int32_t> in_stream(sine_wave);     // Stream generated from sine wave
CsvOutput<int16_t> out(Serial);                         // Output to Serial
AudioInfo from(44100, 2, 32);                                           
AudioInfo to(44100, 2, 16);                                           
FormatConverterStream conv(in_stream);                  // Define input 
StreamCopy copier(out, conv);                           // copies converted sound to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  sine_wave.begin(from, N_B4);
  in_stream.begin(from);
  conv.begin(from, to);

  out.begin(to);
}

void loop(){
    copier.copy();
}

```

## Examples:
- [streams-generator-formatconverter-i2s](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-stream/streams-generator-formatconverter-i2s/streams-generator-formatconverter-i2s.ino)

## Final Comments

This class is very flexible and convenient to use. However if you need to save some milliseconds in your processing, it is a bit more efficient to use the dedicated class if you need to change only a single parameter: e.g. the sample_rate:

- [ChannelFormatConverterStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_channel_format_converter_stream.html)
- [NumberFormatConverterStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_number_format_converter_stream.html)
- [NumberFormatConverterStreamT](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_number_format_converter_stream_t.html)
- [ResampleStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_resample_stream.html)

The NumberFormatConverterStreamT is a templated class that also supports unsigned integers and floats! 
