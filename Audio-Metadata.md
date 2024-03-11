Music metadata is the identifying data embedded in a music file, comprised of text-based meta tags that are attached via metadata containers (ID3v1 and ID3v2 being by far the most widespread), providing information like the artist’s name and the song’s title, associated genres.

This library supports __ID3__ and __Icecast__ Metadata.

### ID3 Metadata

I have extended my [arduino-audio-tools]() project to provide access to __MP3 Meta Data__.
[ID3 is the metadata container](https://en.wikipedia.org/wiki/ID3) which is most often used in conjunction with the __MP3__ audio file format. It allows information such as the title, artist, album, track number, and other information about the file to be stored in the file itself.

Both versions of ID3 (__ID3v1__ and __ID3v2__) are supported. I currently however only provide the information that is available in both which is:

- Artist
- Album
- Title
- Genre

The [MetaDataID3](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_meta_data_i_d3.html) class is used as stream output destination and you register your callback method with ```setCallback()```:

```C++
#include "AudioTools.h"
#include "sample-12s.h"

MemoryStream mp3(sample_12s_mp3, sample_12s_mp3_len);
MetaDataID3 out;
StreamCopy copier(out, mp3); // copy in to out
bool title_printed = false;

// callback for meta data
void printMetaData(MetaDataType type, const char* str, int len){
  Serial.print("==> ");
  Serial.print(MetaDataTypeStr[type]);
  Serial.print(": ");
  Serial.println(str);
  title_printed = true;
}

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  out.setCallback(printMetaData);
  out.begin();
  mp3.begin();
}

void loop(){
    copier.copy();
}
```

The [complete example](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/streams-memory_mp3-metadata) is available on Github. In your final application you will most likely use a MultiOutput, so that you can also send the MP3 data stream to a decoder, so that you can play the related audio.

### Icecast

The Icecast protocol is also providing metadata: In this case you can just use an IcyStream.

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
  title_printed = true;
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
  url.setCallback(printMetaData);
  url.begin("http://peacefulpiano.stream.publicradio.org/peacefulpiano.aac","audio/aac");

}

void loop(){
  copier.copy();
}
```
