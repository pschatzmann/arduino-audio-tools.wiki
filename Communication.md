This page covers how to transmit audio between devices — over a wire or wirelessly (e.g. WiFi/Bluetooth on ESP32) — and how to avoid the most common problems: running out of bandwidth, buffer overflows/underflows and clock drift. Each protocol has its own page with the classes, examples and things to consider.

- [Protocols](#protocols)
- [Choosing a protocol](#choosing-a-protocol)
- [Bandwidth Requirements](#bandwidth-requirements)
- [Buffer Overflows / Underflows](#buffer-overflows--underflows)
- [Clock drift](#clock-drift)
- [Framing and error correction](#framing-and-error-correction)
- [Networking Setup](#networking-setup)

## Protocols

**Network (WiFi / Ethernet)**

Protocol | Description
---------|------------
[TCP/IP](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-TCP-IP) | stream audio over a plain TCP connection (WiFiClient/WiFiServer) - reliable, with flow control
[UDP](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-UDP) | `UDPStream`: low latency, no flow control, lost packets are not repeated
[HTTP Server](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-HTTP-Server) | `AudioWAVServer`, `AudioEncoderServer` ...: provide audio to browsers and players
[HTTP Client](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-HTTP-Client) | `URLStream`, `ICYStream` ...: play internet radios and files from web servers
[HLS](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-HLS) | `HLSStream`: HTTP Live Streaming (m3u8 playlists)
[RTSP Server](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-RTSP-Server) | provide audio to VLC, ffplay or Home Assistant
[RTSP Client](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-RTSP-Client) | receive audio from an RTSP server or IP camera
[VBAN](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-VBAN) | `VBANStream`: the protocol of VoiceMeeter
[AOO](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-AOO) | Audio over OSC ([arduino-aoo](https://github.com/pschatzmann/arduino-aoo)): UDP with jitter buffer, resend of lost packets, clock drift compensation and mixing; compatible with the official aoo library (Pure Data, SuperCollider)
[WebSockets](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-WebSockets) | `WebSocketOutput`: send audio to browsers
[MQTT](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-MQTT) | send audio as MQTT messages
[FTP](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-FTP) | play and store files on an FTP server
[SMB](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-SMB) | play files from a Windows share or NAS
[DLNA](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-DLNA) | become a DLNA/UPnP media renderer
[Snapcast](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-Snapcast) | synchronized multiroom audio client
[Low Latency Streaming](https://github.com/pschatzmann/arduino-audio-tools/wiki/Low-Latency-Streaming-of-Audio) | how to get the delay down

**Wireless (no network)**

Protocol | Description
---------|------------
[A2DP (Bluetooth)](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-A2DP) | receive from phones, send to Bluetooth speakers (ESP32 only)
[ESP-NOW](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-ESP-NOW) | `ESPNowStream`: direct link between ESP32 devices, no access point needed
[LoRa](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-LoRa) | `AudioLoRa`: long range, but a very small bandwidth
[NRF24](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-NRF24) | `NRF24Stream`: cheap 2.4 GHz radio modules, low latency

**Wired**

Protocol | Description
---------|------------
[Serial](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-Serial) | UART/RS485, with flow control, framing and error correction
[SPI](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-SPI) | `SPIAudioMaster` / `SPIAudioSlave`: fast link between two ESP32; `SPIRegAudioMaster` / `SPIRegAudioSlave`: register based, slave on ESP32, RP2040 and STM32 (TinySPISlave)
[USB Audio](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-USB-Audio-Class-2.0) | become a USB sound card

**Video and audio**

- [Streaming Video and Audio via a Webserver](https://github.com/pschatzmann/arduino-audio-tools/wiki/Streaming-Video-and-Audio-via-a-Webserver)
- [Streaming Video and Audio via RTSP](https://github.com/pschatzmann/arduino-audio-tools/wiki/Streaming-Video-and-Audio-via-RTSP)

The examples are in [examples-communication](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication).

## Choosing a protocol

- __Reliable delivery__: TCP/IP, HTTP, Serial with flow control, SPI and ESP-NOW with acknowledgments. The data arrives completely, but the delay can vary.
- __Low latency__: UDP, ESP-NOW, NRF24, VBAN. Lost data is not repeated: use PCM (a lost packet is a short glitch) or a codec that can resync. [AOO](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-AOO) adds a jitter buffer and requests lost packets again.
- __Interoperability__ with PCs, phones and players: HTTP, RTSP, HLS, VBAN, AOO, DLNA, Snapcast, A2DP, USB.
- __No WiFi network__: ESP-NOW, A2DP, NRF24, LoRa, Serial, SPI.

## Bandwidth Requirements

You can transmit audio information over a __wire__ or __wirelessly__. It is important that the transmitted amount of audio data is below the __transmission capacity__ of the medium (e.g. by limiting the channels, the sample rate or the bits per sample). Otherwise you run into __buffer underflows__ and the playback of audio is breaking up.

For a sample rate of 44100 with 2 channels and 16 bit data you need to transmit 44100 * 2 channels * 2 bytes = 176400 bytes per second. Using a serial communication with 8N1 (10 bits per byte) this gives 176400 * 10 = 1'764'000 bps!

Format | Bytes per second | kbit/s
-------|------------------|-------
8000 Hz, mono, 16 bit | 16000 | 128
16000 Hz, mono, 16 bit | 32000 | 256
44100 Hz, stereo, 16 bit | 176400 | 1411
48000 Hz, stereo, 32 bit | 384000 | 3072

Therefore you should also consider using [one of the many supported CODECs](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio) to decrease the transmitted amount of data! I can recommend the following codecs for this purpose:

- [adpcm](https://github.com/pschatzmann/adpcm): 4:1, very little processing
- [sbc](https://github.com/pschatzmann/arduino-libsbc): the codec of Bluetooth
- [lc3](https://github.com/pschatzmann/arduino-liblc3): high quality at a low bit rate
- [aptx](https://github.com/pschatzmann/arduino-libopenaptx): 4:1, low latency
- [opus](https://github.com/pschatzmann/arduino-libopus): very good, but needs more processing power
- [codec2](https://github.com/pschatzmann/arduino-codec2): speech at 0.7 - 3.2 kbit/s (e.g. for LoRa)

Use the [MeasuringStream](https://github.com/pschatzmann/arduino-audio-tools/wiki/Measuring-the-Data-Thruput) to determine the real throughput.

## Buffer Overflows / Underflows

Please note that some communication methods or protocols do not offer any flow control (e.g. UDP or Serial):

- If the data source is providing the data at the __correct rate__ (e.g. I2S, Analog) you only need to make sure that this rate is below the capacity of the line (as described above).
- If the data source is __not limited__ to the audio rate (e.g. Files, URL, generators...) you need to make sure that your receiving side can process the data faster than the sending side to prevent any __buffer overflow__ and lost data. You have two options to handle this:
  - Add a __Throttle on the sender side__ to limit the sending speed to the output speed on the receiving side. This is only possible if you deal with PCM data. This is no option if the data has an undefined or variable compression ratio (e.g. MP3).
  - Use a protocol that provides __flow control__ (TCP/IP, Serial with CTS/RTS, SPI, ESP-NOW with acknowledgments) or implement your own flow control logic to block the sending of data when the receive buffer is full (see the XON/XOFF example in [Serial](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-Serial)).

```C++
Throttle throttle(udp);              // limit the sending speed to the audio rate
StreamCopy copier(throttle, sound);
...
throttle.begin(info);
```

On the receiving side a __buffer__ (e.g. a `QueueStream` filled by a separate task) absorbs short interruptions of the network: start the playback only when it is filled to a certain level.

## Clock drift

Even if the sender is throttled correctly, the clocks of the sender and the receiver are never exactly the same: e.g. a sender that samples at 44100 Hz may in reality provide 44102 samples per second, while the DAC of the receiver plays 44098. Over minutes the receive buffer slowly fills up (overflow) or runs empty (underflow) - you hear a click every few minutes. Solutions:

- __Flow control__: with a protocol that blocks the sender (TCP/IP, Serial with flow control, SPI) the receiver determines the speed and there is no drift - but the sender must be able to wait (a file or URL, not a microphone).
- __AdaptiveResamplingStream__ ([doc](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_adaptive_resampling_stream.html), `AudioTools/Communication/AdaptiveResamplingStream.h`): a buffer on the receiving side that resamples the audio slightly faster or slower, so that its fill level stays constant (with a PID controller and a Kalman filter). Write to it and read from it in separate tasks and use a thread-safe buffer (`setBuffer()`). `AdaptiveResamplingBuffer` provides the same as a `BaseBuffer`.
- __AudioSyncWriter / AudioSyncReader__ (`AudioTools/Communication/AudioSync.h`): for bidirectional links: the receiver tells the sender how much data it can take.
- __Synchronized protocols__ like [Snapcast](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-Snapcast) handle this for you; the [AOO](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-AOO) receiver resamples adaptively.

## Framing and error correction

Some links (e.g. a UART) don't detect lost or wrong bytes. These classes help - they are described in [Serial](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-Serial):

- `HDLCStream`: frames with a CRC: the receiver only gets complete and valid frames
- `ObjectStream`: each write is sent with its size, so the receiver gets the same blocks
- `HammingFEC`, `ReedSolomonFEC`: forward error correction - wrong bits are repaired
- `BinaryContainerEncoder` / `BinaryContainerDecoder`: put encoded frames into records, so that a decoder can resync

## Networking Setup

Networking was initially part of the core functionality, but it has been moved to be optional to optimize resource usage. To use the HTTP client and server functionality use the following include:

```C++
#include "AudioTools.h"
#include "AudioTools/Communication/AudioHttp.h"
```

In `AudioToolsConfig.h` the available functionality is defined for [each platform](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/PlatformConfig):

```C++
#define USE_ETHERNET      // Use the Arduino Ethernet library (e.g. for the Ethernet Shield)
#define USE_WIFI          // Use the (ESP) WiFi library
#define USE_AUDIO_SERVER  // Activate the Server functionality
#define USE_URL_ARDUINO   // Activate the URLStream
```

The HTTP client classes (`URLStream`, `ICYStream`, the buffered variants and the IDF based `URLStreamESP32` ...) are described in [HTTP Client](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-HTTP-Client).

Further information can be found in my [blogs](https://www.pschatzmann.ch/home/tag/communications/)...
