DLNA (UPnP AV) is how media players, NAS systems, smart TVs and phone apps find each other in the home network and play media on each other. With [arduino-dlna](https://github.com/pschatzmann/arduino-dlna) (install it) your microcontroller can become a __DLNA media renderer__: it appears as a speaker in DLNA control apps (e.g. BubbleUPnP, foobar2000 or the media server of your NAS), which tell it which URL to play, and arduino-audio-tools plays it. See [Communication](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication) for the general considerations.

### Media renderer

From [dlna-audio-renderer.ino](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/dlna/dlna-audio-renderer): arduino-dlna handles the DLNA protocol, and reports what the controller wants as events; the sketch implements them with an [AudioPlayer](https://github.com/pschatzmann/arduino-audio-tools/wiki/The-Audio-Player-Class) that plays URLs:

```C++
#include "WiFi.h"
#include "dlna.h"  // https://github.com/pschatzmann/arduino-dlna
#include "AudioTools.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/Communication/AudioHttp.h"
#include "AudioTools/Disk/AudioSourceURL.h"
#include "AudioTools/AudioCodecs/CodecHelix.h"
#include "AudioTools/Concurrency/RTOS.h"
#include "AudioTools/Concurrency/AudioPlayerThreadSafe.h"

// DLNA
const int port = 9000;
WiFiServer wifi(port);
HttpServer<WiFiClient, WiFiServer> server(wifi);
UDPService<WiFiUDP> udp;
DLNAMediaRenderer<WiFiClient> media_renderer(server, udp);

// AudioPlayer that plays the URL it gets from the controller
URLStream url;
AudioSourceDynamicURL source(url);
AudioBoardStream i2s(AudioKitEs8388V1);
MultiDecoder multi_decoder;
AACDecoderHelix dec_aac;
MP3DecoderHelix dec_mp3;
WAVDecoder dec_wav;
AudioPlayer player(source, i2s, multi_decoder);

// the DLNA events come from another task: use a thread-safe player
QueueRTOS<AudioPlayerCommand> queue(20, portMAX_DELAY, 5);
AudioPlayerThreadSafe<QueueRTOS> player_save(player, queue);
Task dlna_task("dlna", 8000, 10, 0);

void handleMediaEvent(MediaEvent ev, DLNAMediaRenderer<WiFiClient>& mr) {
  switch (ev) {
    case MediaEvent::SET_URI:
      source.clear();
      player_save.setPath(mr.getCurrentUri());
      player_save.begin(0, media_renderer.isActive());
      break;
    case MediaEvent::PLAY: player_save.setActive(true); break;
    case MediaEvent::PAUSE: player_save.setActive(false); break;
    case MediaEvent::STOP: player_save.end(); url.end(); break;
    case MediaEvent::SET_VOLUME: player_save.setVolume(mr.getVolume() / 100.0); break;
    case MediaEvent::SET_MUTE: player_save.setMuted(mr.isMuted()); break;
    default: break;
  }
}
```

In `setup()` the decoders are registered with the `MultiDecoder` (`audio/aac`, `audio/mpeg`, `audio/wav`), the renderer is started with `media_renderer.setBaseURL(WiFi.localIP(), port)`, `setMediaEventHandler(handleMediaEvent)` and `begin()`, and a task runs `media_renderer.loop()`. When a file has finished, the example reports it with `media_renderer.setPlaybackCompleted()` (see the full example).

### Things to consider

- __Formats__: the controller may send any format the media server provides - register a decoder for each format you want to support; a `MultiDecoder` selects it from the content type.
- __Threads__: DLNA requests arrive in their own task while the audio is played in `loop()`: change the player only via `AudioPlayerThreadSafe`.
- More DLNA examples that don't depend on arduino-audio-tools (e.g. a media server or a control point) are in [arduino-dlna/examples](https://github.com/pschatzmann/arduino-dlna/tree/main/examples).
