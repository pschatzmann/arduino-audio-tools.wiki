[AoO - Audio over OSC](https://git.iem.at/aoo/aoo) is a message based real-time audio streaming protocol that uses [Open Sound Control](https://opensoundcontrol.stanford.edu/) as its wire format: it sends audio from arbitrary senders (sources) to arbitrary receivers (sinks) over UDP. Unlike plain [UDP](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-UDP) the receiver knows the format, buffers the data as jitter buffer, requests lost packets again, compensates the clock drift and can mix several senders. It is the protocol of the [official aoo library](https://git.iem.at/aoo/aoo), which is also available for Pure Data and SuperCollider.

The implementation is provided by the separate [arduino-aoo](https://github.com/pschatzmann/arduino-aoo) library, which is based on the AudioTools. See [Communication](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication) for the general considerations.

### Installation

```bash
cd ~/Documents/Arduino/libraries
git clone https://github.com/pschatzmann/arduino-audio-tools.git
git clone https://github.com/pschatzmann/arduino-aoo.git
```

For Opus you also need the [arduino-libopus](https://github.com/pschatzmann/arduino-libopus) library.

### The classes

Class | Description
------|------------
`AOOSender` | an audio sink (`AudioOutput`): encodes (PCM by default, or any AudioTools encoder, e.g. Opus) and sends the audio; answers resend requests, pings, invitations
`AOOReceiver` | an audio source (`AudioStream`): receives, buffers and decodes the audio of one or several senders and mixes them; pull the audio with a `StreamCopy`
`AOOReceiverTask` | same as `AOOReceiver`, but the messages are received in a separate task (ESP32: on the other core)
`AOOStreamUDP` | UDP transport (unicast or multicast)
`AOOStreamSerial` | serial transport with HDLC framing

### Sending

```C++
#include "AudioTools.h"
#include "AOO.h"

AudioInfo info(48000, 1, 16);
SineWaveGenerator<int16_t> sineWave;
GeneratedSoundStream<int16_t> sound(sineWave);
Throttle throttled(sound);  // the generator is faster than real time
AOOStreamUDP udp(IPAddress(192, 168, 1, 44), 9999);  // receiver
AOOSender sender(1, udp);   // source id 1
StreamCopy copier(sender, throttled);

void setup() {
  // connect to WiFi ...
  sineWave.begin(info, N_B4);
  throttled.begin(info);
  auto cfg = sender.defaultConfig();
  cfg.copyFrom(info);
  // cfg.redundancy = 2;  // send each block twice
  sender.begin(cfg);
}

void loop() { copier.copy(); }
```

### Receiving

```C++
#include "AudioTools.h"
#include "AOO.h"

AudioInfo info(48000, 2, 16);  // output format: all senders are converted to it
AOOStreamUDP udp(9999);
AOOReceiver receiver(1, udp);  // sink id 1
I2SStream i2s;
StreamCopy copier(i2s, receiver);

void setup() {
  // connect to WiFi ...
  auto cfg_i2s = i2s.defaultConfig(TX_MODE);
  cfg_i2s.copyFrom(info);
  i2s.begin(cfg_i2s);
  auto cfg = receiver.defaultConfig();
  cfg.copyFrom(info);
  receiver.begin(cfg);
}

void loop() { copier.copy(); }
```

To check the received data you can replace the I2SStream with a `CsvOutput` (paced with a `Throttle`): use a low sample rate on a microcontroller, because a CSV line per frame needs a lot of bandwidth.

### Opus

Register the codec on both sides; like the official library one Opus stream per channel is used:

```C++
#include "AudioTools/AudioCodecs/CodecOpusMultiStream.h"

OpusMultiStreamAudioEncoder opus;  // sender
opus.config().default_channel_mapping = OPUS_CHANNEL_MAPPING_SEPARATE;
opus.config().frame_sizes_ms_x2 = OPUS_FRAMESIZE_20_MS;
sender.setEncoder("opus", opus);

receiver.addDecoder("opus", []() {  // receiver: a new decoder for each sender
  auto* decoder = new OpusMultiStreamAudioDecoder();
  decoder->config().default_channel_mapping = OPUS_CHANNEL_MAPPING_SEPARATE;
  return (AudioDecoder*)decoder;
});
```

On the ESP32 increase the loop stack size for Opus (e.g. `SET_LOOP_TASK_STACK_SIZE(30000)`) and use `complexity = 1` on the sender.

### Error correction

The receiver primes its buffer (`buffer_depth` blocks) to half before it starts the playback and fills missing blocks with silence. Measured with a 440 Hz sine (48 kHz mono) and random loss in both directions; "gaps" is the silence the output had to play:

Method | 5% loss | 10% loss | 20% loss
-------|---------|----------|---------
Opus 20 ms, no error correction | 280 ms | 540 ms | 900 ms
Opus 20 ms, resend requests (default) | 0 ms | 100 ms | 340 ms
Opus 20 ms, redundancy 2 | 20 ms | 40 ms | 140 ms
Opus 20 ms, resend + redundancy 2 | 0 ms | 20 ms | 60 ms
PCM 256 frames, no error correction | 280 ms | 510 ms | 780 ms
PCM 256 frames, redundancy 2 | 20 ms | 85 ms | 190 ms

- __Resend requests__ (receiver: `recovery_max_requests` = 1, default) cost almost no bandwidth, but the resent block must arrive before the playback reaches it: the buffer delay `(buffer_depth / 2) x block time` must be clearly larger than `recovery_wait_ms` + round trip time. This is the case for Opus with 20 ms frames (100 ms); for small PCM blocks use `buffer_depth = 20` or bigger blocks.
- __Redundancy__ (sender: `redundancy = 2`) is the most robust against random loss, but doubles the bandwidth.
- On __WiFi__ (ESP32-S3) 97 - 99.9% of the blocks arrived; the losses typically come in bursts of up to a second which no method can fully cover. Opus with 20 ms frames was the most robust choice.
- __Clock drift__: `adaptive_resampling` (default) adjusts the playback rate by up to `max_resample_percent` (0.5%) to keep the buffer half full.

### Interoperability

The implementation has been tested in both directions against the official aoo library (PCM and Opus, on the desktop and with an ESP32-S3 over WiFi): e.g. you can receive the audio of a microcontroller in Pure Data or SuperCollider, or send audio from there to a microcontroller. Use the same ids and ports on both sides (the examples use sink id 1 on port 9999 and the source port 9998, like the official examples).

### Examples and documentation

- [Examples](https://github.com/pschatzmann/arduino-aoo/tree/main/examples): sender, receiver, receiver with task
- [Quick start](https://github.com/pschatzmann/arduino-aoo/blob/main/doc/quickstart.md) and [architecture](https://github.com/pschatzmann/arduino-aoo/blob/main/doc/architecture.md) with all configuration options
- [Desktop build and tests](https://github.com/pschatzmann/arduino-aoo/blob/main/doc/desktop-build.md)
- [AoO protocol specification](https://git.iem.at/aoo/aoo/-/blob/master/doc/aoo_protocol.md)
