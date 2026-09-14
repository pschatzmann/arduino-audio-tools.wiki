This page covers how to transmit audio between devices — over a wire or wirelessly (e.g. WiFi/Bluetooth on ESP32) — and how to avoid the two most common problems: running out of bandwidth and buffer overflows/underflows.

- [Protocols & Examples](#protocols--examples)
- [Bandwidth Requirements](#bandwidth-requirements)
- [Buffer Overflows / Underflows](#buffer-overflows--underflows)
- [Networking Setup](#networking-setup)
- [HTTP Client](#http-client)

## Protocols & Examples

I am currently providing examples for:

**Network**

- [TCP/IP](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/ip)
- [UDP](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/udp)
- [HTTP Server](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/http-server)
- [HTTP Client](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/http-client)
- [FTP](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/ftp)
- [MQTT](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/mqtt)
- [RTSP](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/rtsp): [Tutorial](https://github.com/pschatzmann/arduino-audio-tools/wiki/RTSP-Server)
- [Snapcast](https://github.com/pschatzmann/arduino-snapclient/tree/main/examples)
- [VBAN](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/vban)
- [HLS](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/hls)
- [WebSockets](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/sandbox/websockets)
- [DLNA](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/dlna)

**Other**

- [Serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/serial)
- [Bluetooth/A2DP](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/a2dp)
- [ESP-NOW](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/esp-now)
- [LoRa](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/lora)
- [NRF24](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/nrf24)
- [USB Audio](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/usb)

## Bandwidth Requirements

You can transmit audio information over a __wire__ or (e.g. if you have an ESP32) __wirelessly__. It is important that you make sure that the transmitted amount of audio data is below the __transmission capacity__ of the medium (e.g. by limiting the channels, the sample rate or the bits per sample). Otherwise you run into __buffer underflows__ and the playback of audio is breaking up.

For a sample rate of 44100 with 2 channels and 16 bit data you need to be able to transmit faster then 44100 * 2 channels * 2 bytes = 176400 bytes per second. Using a serial communication with a stop bit this gives 176400 * 9 = 1'587'600 bps!

Therefore you should also consider using [one of the many supported CODECs](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio) to decrease the transmitted amount of data!

I can recommend the following codecs for this purpose:

- [adpcm](https://github.com/pschatzmann/adpcm)
- [sbc](https://github.com/pschatzmann/arduino-libsbc)
- [lc3](https://github.com/pschatzmann/arduino-liblc3)
- [aptx](https://github.com/pschatzmann/arduino-libopenaptx)

## Buffer Overflows / Underflows

Please note that some communication methods or protocols do not offer any flow control (e.g. UDP or Serial):

- If the data source is providing the data at the __correct rate__ (e.g. I2S, Analog) you only need to make sure that this rate is below the capacity of the line (as described above).
- If the data source is __not limited__ to the audio rate (e.g. Files, URL, Serial...) you need to make sure that your receiving side can process the data faster than the sending side to prevent any __buffer overflow__ and lost data. This is e.g. a problem when you want to play back the data. You have two options to handle this:
  - Add a __Throttle on the sender side__ to limit the sending speed to the output speed on the receiving side. This is only possible if you deal with PCM data. This is no option if the data has an undefined or variable compression ratio (e.g. MP3).
  - Use a protocol that provides __flow control__ (TCP/IP, Serial with CTS/RTS) or implement your own flow control logic to block the sending of data when the receive buffer is full: this prevents lost data from buffer overflows!

## Networking Setup

Networking was initially part of the core functionality, but it has been moved to be optional to optimize resource usage.

To use the HTTP client and server functionality just use the following include:

```C++
#include "AudioTools.h"
#include "AudioTools/Networking/AudioHttp.h"
```

In `AudioConfig.h` the available functionality is defined for [each platform](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/PlatformConfig):

```C++
#define USE_ETHERNET      // Use the Arduino Ethernet library (e.g. for the Ethernet Shield)
#define USE_WIFI          // Use the (ESP) WiFi library
#define USE_AUDIO_SERVER  // Activate the Server functionality
#define USE_URL_ARDUINO   // Activate the URLStream
```

## HTTP Client

The following classes can be used as an HTTP client and implement the [AbstractURLStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_abstract_u_r_l_stream.html) API:

- `URLStream`: Supports HTTP GET, POST, PUT and DELETE
- `ICYStream`: Supports the ICY protocol
- `URLStreamBuffered`: Using a buffer that is filled by a task
- `ICYStreamBuffered`: Using a buffer that is filled by a task

The classes above depend on the Arduino Networking API. It's also useful to have this functionality working for the ESP32 outside of Arduino, so the following implementations depend only on the IDF:

- `URLStreamESP32`
- `ICYStreamESP32`
- `URLStreamBufferedESP32`
- `ICYStreamBufferedESP32`

Further information can be found in my [blogs](https://www.pschatzmann.ch/home/tag/communications/)...
