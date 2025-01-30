You can measure the data thurput with the help of the [MeauringStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_measuring_stream.html) class. This class can be used as final output or in a chain both on the input or output side!




By default the result is reported in __bytes per second__ if the frame size is not known and in __frames per second__  if it is defined.

If you know the total (e.g. file) size, this class can also be used to estimate the total or open processing time based on the actual progress. 

### As Final Output

The thruput speed (in frames per second) is logged to serial after every 10 reads or writes to io:

```C++

AudioInfo info(44100, 2, 16)
MeasuringStream io(10, Serial);

void setup() {
  out.begin(info);
}

```

### In a Processing Chain (on the Output Side)

The thruput speed (in frames per second) is logged to serial after every 10 reads or writes to io. The final data output goes to the File if you write data or the intput comes from the file if you read data from io.

```C++

AudioInfo info(44100, 2, 16)
File file
MeasuringStream io(file, 10, Serial);

void setup() {
  out.begin(info);
}

```

### Estimating Times
You can calculate the exact runtime for a WAV file quite easily from it's size and it's audio information in it's header. 

For MP3 this is much more difficult, but an easy approach (that works for all cases) is to estimate the total and open times while we are doing the processing. We can use the MeasuringStream to do this estimates. All we need to know is the total (file) size:

```C++

#include <SPI.h>
#include <SD.h>
#include "AudioTools.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"

const int chipSelect=PIN_AUDIO_KIT_SD_CARD_CS;
AudioBoardStream i2s(AudioKitEs8388V1); // final output of decoded stream
EncodedAudioStream decoder(&i2s, new MP3DecoderHelix()); // Decoding stream
MeasuringStream measure(decoder);
StreamCopy copier; 
File audioFile;

void setup(){
  Serial.begin(115200);
  AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Info);  

  // setup audiokit before SD!
  auto config = i2s.defaultConfig(TX_MODE);
  config.sd_active = true;
  i2s.begin(config);

  // setup file
  SD.begin(chipSelect);
  audioFile = SD.open("/ZZ Top/Unknown Album/Lowrider.mp3");

  // setup I2S based on sampling rate provided by decoder
  decoder.begin();

  // begin copy
  //copier.setCheckAvailableForWrite(false);
  copier.begin(measure, audioFile);

  // start measuring
  measure.begin();

}

void printInfo() {
  Serial.print("Bytes since begin: ");
  Serial.println(measure.bytesSinceBegin());

  Serial.print("Time since begin sec: ");
  Serial.println(measure.timeSinceBegin()/1000);

  Serial.print("File size: ");
  Serial.println(audioFile.size());

  Serial.print("Estimated total sec: ");
  Serial.println(measure.estimatedTotalTimeFor(audioFile.size())/1000);

  int sec =  measure.estimatedOpenTimeFor(audioFile.size()) / 1000;
  Serial.print("open sec: ");
  Serial.println(sec);

}

void loop(){
  if (!copier.copy()) {
    stop();
  }

  printInfo();
}

```

