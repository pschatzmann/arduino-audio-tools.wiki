You can transmit audio information over a __wire__ or (e.g. if you have an ESP32) __wirelessly__. It is important that you make sure that the transmitted amount of audio data is below the __transmission capacity__ of the medium (e.g. by limiting the channels, the sample rate or the bits per sample).

For a sample rate of 44100 with 2 channels and 16 bit data you need to be able to transmit faster then 44100 * 2 channels * 2 bytes = 176400 bytes per second. Using a serial communication with a stop bit this gives 176400 * 9 = 1'587'600 bps!  

Therefore should also consider to use [one of the many supported CODECs](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio) to decrease the transmitted amount of data!

## Protocols

- [serial](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/serial)
- [Bluetooth/A2DP](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/a2dp)
- [tcp/ip](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/ip)
- [udp](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/udp)
- [esp-now](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/esp-now)
- [ftp](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/ftp)
- [mqtt](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/mqtt)
- [rtsp](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/rtsp)
- [snapcast](https://github.com/pschatzmann/arduino-snapclient/tree/main/examples)
- [vban](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/vban)
- [http server](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver)
- [http client](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream) (all examples starting with streams-url)
