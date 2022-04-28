## Introduction

Traditional streaming protocols, such as __RTSP and RTMP__, support low-latency streaming. These are quite complex to implement and I did not find any efficient library which would work properly on a microcontroller e.g. on an ESP32. I tried to migrate the [live555](https://github.com/pschatzmann/live555) project, but so far I did not manage to have it working properly.

We could use __Bluetooth__ with my [A2DP library](https://github.com/pschatzmann/ESP32-A2DP) but the lag (of more then half a second) is too big to be useful if we want to use an instrument and live playing. If you do not care about latency, it is however still an good option.

Finally you can also just implement a __Webserver__ which just returns audio data as demonstrated in [these examples](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-webserver)

So I thought it is best to make one step back and just use __regular communication protocols__ to send Audio just as raw binary data over the wire. 

## Data Synchronization

In theory, if we send the data out in one defined rate and we process output it on the receiving system with the same rate, we should be fine. In practice however if the clocks and speeds of both systems are not synchronized, we will run into buffer overflows or underflows. It is thus far easier to send the data __as fast as possible__ and just __block on the receiving__ system when the buffer is full. This approach works well with all recorded data or data which is created via DSP algorithms. This is by the way also how A2DP works!
Latency can be controlled with the buffer size: A small buffer size leads to a low latency. 

## Data Representation

On Microcontrollers, audio data is usually just __a stream of int16_t data__. A problem is, that different processors represent numbers in different ways: __Endianness__ is the order or sequence of bytes of a word of digital data in computer memory. It is primarily expressed as __big-endian__ or __little-endian__. To simplify things we assume that we just exchange data between systems with the same endianness!

## Protocols

###  TCP/IP

This is by far the simplest solution. We can use TCP/IP to push audio data from the sender to a receiver. If we use blocking I2S writes, the protocol will make sure that the sending is stalled when the I2S buffer is full. So we do not need to provide any specific synchronization logic and we can control the __latency__ with the __I2S buffer size__.

- [communication_ip_send](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-ip-send/communication-ip-send.ino)

First I tested the sending speed to my McBook with the help of netcat: "nc -l -p 8000 > /dev/null": I was getting a thruput of __32000 to 37000 bytes per second!__. This corresponds to a __sample rate__ of 8000 using stereo and __16000 samples per second in mono__ using int16_t data.  

- [communication_ip_receive](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-ip-receive/communication-ip-receive.ino)

To my disappointment however I will get on the receiving side just __3000 bytes per second__ (which some bursts where it is getting to normal speed: around 32000 bytes per second). So there is definitely something wrong on the receiving side!
Strangely the related tests with netcat (e.g. nc -w 2 192.168.1.39 8000 < x.data) were giving real good rates around 130'000 bytes!

So it seems that __the issue is only in the transmission between 2 ESP32 devices__!

After some research I found that the issue is related to the modem sleep setting: calling __esp_wifi_set_ps(WIFI_PS_NONE)__ disables modem sleep entirely and with this I am getting a __stable 32000 bytes per second__! 

With this low band width however we will need to use a __codec__ to get some reasonable sampling rates.

### ESP NOW

__ESP-NOW__ is a protocol developed by Espressif, which enables multiple devices to communicate with one another without using Wi-Fi. 

I was missing a proper implementation that is based on __Arduino Streams__, so I have added one to my [Arduino Audio Tools](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/basic-a2dp-audiokit/basic-a2dp-audiokit.ino) Library.

Here are the related __example Arduino sketches__:

- [communication-espnow-send](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-espnow-send/communication-espnow-send.ino)
- [communication-espnow-receive](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-espnow-receive/communication-espnow-receive.ino)
- [communication-espnow-receive_measure](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-espnow-receive_measure/communication-espnow-receive_measure.ino)

When I was doing my tests, I first noticed that some audio data gets lost on the receiving side and it took quite some time until I figured out that I need to a blocking write to the buffer (and wait until enough memory is available again). The stream read is nice to have so that we have a consistent interface, but in real life it is much more efficient to provide a callback in the config where we e.g. just do a blocking write to i2s. 

I was measuring 33000 to 37000 bytes per second which gives __16500 samples/second in mono__ and  8250 samples per second in stereo. This is good enough for some basic audio but insufficient for HIFI music. 

So the conclusion here is as well, that we should use a __low latency codec which is compressing audio__. 

## CODECS

As we have seen, we will need to use a codec to send and receive the audio data with some proper sampling rate: CD quality e.g. is using 44100.  

I started to __collect some promising low-complexity codecs__ and converted them to Arduino libraries:

- [sbc](https://github.com/pschatzmann/arduino-libsbc)
- [lc3](https://github.com/pschatzmann/arduino-liblc3)
- [aptx](https://github.com/pschatzmann/arduino-libopenaptx)

### Example Sketches

Detailed Information on [how to use the codecs can be found in the wiki](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio). Examples using e.g the aptx codec will look as follows:

- [communication-codec-espnow-send](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-codec-espnow-send/communication-codec-espnow-send.ino)
- [communication-codec-espnow-receive_measure](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-codec-espnow-receive_measure/communication-codec-espnow-receive_measure.ino)
- [communication-codec-espnow-receive](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-codec-espnow-receive/communication-codec-espnow-receive.ino)
- [communication-codec-espnow-send](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-codec-espnow-send/communication-codec-espnow-send.ino)
- [communication-codec-espnow-receive_measure](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-codec-espnow-receive_measure/communication-codec-espnow-receive_measure.ino)
- [communication-codec-espnow-receive](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/communication-codec-espnow-receive/communication-codec-espnow-receive.ino)
 
