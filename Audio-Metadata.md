Music metadata is the identifying data embedded in a music file, comprised of text-based meta tags that are attached via metadata containers (ID3v1 and ID3v2 being by far the most widespread), providing information like the artist’s name and the song’s title, associated genres.

This library supports __ID3__ and __Icecast__ Metadata.

### ID3 Metadata

[ID3 is the metadata container](https://en.wikipedia.org/wiki/ID3) which is most often used in conjunction with the __MP3__ audio file format. It allows information such as the title, artist, album, track number, and other information about the file to be stored in the file itself.

Both versions of ID3 (__ID3v1__ and __ID3v2__) are supported. I currently however only provide the information that is available in both which is:

- Artist
- Album
- Title
- Genre

The [MetaDataOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_meta_data_output.html) class is used as stream output destination and you register your callback method with ```setCallback()```:

```C++
#include "AudioTools.h"
#include "sample-12s.h"

MemoryStream mp3(sample_12s_mp3, sample_12s_mp3_len);
MetaDataOutput out;
StreamCopy copier(out, mp3); // copy in to out

// callback for meta data
void printMetaData(MetaDataType type, const char* str, int len){
  Serial.print("==> ");
  Serial.print(toStr(type));
  Serial.print(": ");
  Serial.println(str);
}

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  mp3.begin();

  out.setCallback(printMetaData);
  out.begin();
}

void loop(){
    copier.copy();
}
```

The [complete example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3-metadata) is available on Github. 

In your final application you will most likely use a [MultiOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_output.html), so that you can also send the MP3 data stream to a decoder, in order to  play the related audio: here is the [related example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-stream/streams-url_mp3-metadata2/streams-url_mp3-metadata2.ino).

### Icecast

The MetaDataOutput also supports __Icecast Metadata__, however you need to configure this in the begin method, e.g. by calling out.begin(true);

```C++
#include "AudioTools.h"
#include "AudioCodecs/CodecMP3Helix.h"


ICYStream url("Phil Schatzmann","sabrina01");
MetaDataOutput out; // final output of decoded stream
StreamCopy copier(out, url); // copy url to decoder

// callback for meta data
void printMetaData(MetaDataType type, const char* str, int len){
  Serial.print("==> ");
  Serial.print(toStr(type));
  Serial.print(": ");
  Serial.println(str);
}

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

// mp3 radio
  url.httpRequest().header().put("Icy-MetaData","1");
  url.begin("http://stream.srg-ssr.ch/m/rsj/mp3_128","audio/mp3");

  out.setCallback(printMetaData);
  out.begin(url.httpRequest()); // determine of ICE metadata
}

void loop(){
  copier.copy();
}

```

The Icecast protocol is also directly providing metadata: In this case you can just use an IcyStream and add the callback method to it.

```C++

#include "AudioTools.h"
#include "AudioCodecs/CodecAACHelix.h"
#include "AudioLibs/AudioBoardStream.h"


ICYStream url("ssid","password");  
I2SStream i2s; // final output of decoded stream
EncodedAudioStream dec(&i2s, new AACDecoderHelix()); // Decoding stream
StreamCopy copier(dec, url); // copy url to decoder

// callback for meta data
void printMetaData(MetaDataType type, const char* str, int len){
  Serial.print("==> ");
  Serial.print(MetaDataTypeStr[type]);
  Serial.print(": ");
  Serial.println(str);
}

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  // setup i2s
  auto config = i2s.defaultConfig(TX_MODE);
  i2s.begin(config);

  // setup I2S based on sampling rate provided by decoder
  dec.begin();

  // aac radio
  url.setMetadataCallback(printMetaData);
  url.begin("http://stream.srg-ssr.ch/m/rsj/mp3_128","audio/mp3");

}

void loop(){
  copier.copy();
}
```

## Metadata and Decoders
Usually the mp3 decoder will be able to ignore non audio data automatically. If the metadata is just too large however this might fail. 
For this case you can use the [MetaDataFilter](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_meta_data_filter.html) class to remove the disturbing metadata.
Just build a chain like this:

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"

I2SStream i2s;                           // Output stream
MP3DecoderHelix mp3;                     // Decoder
EncodedAudioStream decoder(i2s, mp3);    // Decoding stream
MetaDataFilter filter(decoder);          // remove metadata
```
and copy the audio data to the filter.

Alternatively you can use a [MetaDataFilterDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_meta_data_filter_decoder.html)!

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"

I2SStream i2s;                           // Output stream
MP3DecoderHelix mp3;                     // Decoder
MetaDataFilterDecoder filtered_mp3(mp3); // Decoder which removes metadata
EncodedAudioStream decoder(i2s, filtered_mp3);    // Decoding stream
```
This is particularly useful with the [AudioPlayer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_player.html) class.