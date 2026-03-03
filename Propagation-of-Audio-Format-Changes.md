It is important that the audio source and audio destination use the same audio format (sample rate, channels and bits per sample). Usually you can do this yourself when setting up your sketch.

### Automatic Notification

However, there are situations where the format is not known or can dynamically change. E.g when using an AudioDecoder, the decoder determines the audio format when processing the file. In the case of chained audio objects, the successor is automatically calling setAudioInfo on it's successor objects, if this is subclass of AudioStream (e.g. I2SStream) or AudioOutput.

In the case of the decoding scenario following __automatic logic__ is in place:

- The decoder __notifies the EncodedAudioStream__ object.
- The EncodedAudioStream object __notifies the registered destination object__. 

This covers most of the cases including all components on a pipeline.
Please note that calling begin(AudioInfo) is calling a setAudioInfo() on itself and thus triggering the notification of the destination objects.

### Programmatic Notification

However, accordingly you need to make sure yourself that the audio destination is notified when there is __no connection__. This is e.g. the case when you do the decoding on the input side. There are 2 ways to implement this:

- using addNotifyAudioChange() to notify the output
- using setSynchAudioInfo(true) on the copier

```C++
#include "AudioTools.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"
#include "BabyElephantWalk60_mp3.h"

MemoryStream mp3(BabyElephantWalk60_mp3, BabyElephantWalk60_mp3_len);
I2SOutputStream out;  
EncodedAudioStream pcm_source(&mp3, new MP3DecoderHelix()); // output to decoder
StreamCopy copier(out, pcm_source);   

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  
 
  // setup I2s
  out.begin(out.defaultConfig());

  // make sure that i2s is updated
  pcm_source.addNotifyAudioChange(out);

  // setup pcm_source
  pcm_source.begin();
}

void loop(){
  copier.copy();
}

```

### Copy

As mentioned above, the automatic notification chain is broken between the copy source and copy destination. Instead of building the chain via ```addNotifyAudioChange()``` as described above you can ask the copier to synchronize the format from the source to the destination by calling 

```C++
  copier.setSynchAudioInfo(true);  // alternative way
```

