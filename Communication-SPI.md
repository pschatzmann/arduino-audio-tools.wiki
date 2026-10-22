SPI is a fast synchronous bus with a separate clock line. With `SPIAudioMaster` and `SPIAudioSlave` you can send audio from one microcontroller to another at several Mbit/s - e.g. from a main controller to a separate audio processor. In contrast to a [serial](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication-Serial) link the protocol has flow control built in: the master asks the slave how much space is left in its buffer. See [Communication](https://github.com/pschatzmann/arduino-audio-tools/wiki/Communication) for the general considerations.

Both classes are in `AudioTools/Communication/SPI/SPIAudio.h`. They are supported on the ESP32.

### Protocol

The master starts all transactions: a request is `cmd(1) + payload_len(2) + payload`, the slave answers with `status(1) + response_len(2) + response`. The commands are: set the MIME type, set the AudioInfo, write data, get the available / filled buffer size and clear the buffer.

### SPIAudioMaster: sending

[SPIAudioMaster](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_s_p_i_audio_master.html) is an `AudioOutput`: write the audio to it.

```C++
#include "AudioTools.h"
#include "AudioTools/Communication/SPI/SPIAudio.h"

AudioInfo info(44100, 2, 16);
SineGenerator<int16_t> sineWave(32000);
GeneratedSoundStream<int16_t> sound(sineWave);
SPIAudioMaster master(SPI);
StreamCopy copier(master, sound);

void setup() {
  SPI.begin();
  SPIAudioMasterConfig cfg;
  cfg.copyFrom(info);
  cfg.cs_pin = SS;
  cfg.clock_hz = 10000000;
  cfg.is_blocking_write = true;  // wait until the slave has space
  master.begin(cfg);
  master.setAudioInfo(info);  // tell the slave the format
  sineWave.begin(info, N_B4);
}

void loop() { copier.copy(); }
```

Field (`SPIAudioMasterConfig`) | Default | Description
-------------------------------|---------|------------
`cs_pin` | SS | chip select (-1: handled by the hardware)
`clock_hz` | 8000000 | SPI clock
`bit_order`, `data_mode` | MSBFIRST, SPI_MODE0 | SPI settings
`max_payload` | 1024 | max bytes per write command
`is_blocking_write` | false | false: `write()` only sends what fits into the slave's buffer; true: waits for space

With `is_blocking_write = true` the master is slowed down to the speed at which the slave consumes the data - so a generator or file needs no `Throttle`.

### SPIAudioSlave: receiving

[SPIAudioSlave](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_s_p_i_audio_slave.html) is an `AudioStream`: it writes the received data into a buffer that you provide, and you read it from there. On the ESP32 it uses the hardware SPI slave driver: each call of `process()` handles one byte of the SPI transfer, so call it continuously in a separate task:

```C++
#include "AudioTools.h"
#include "AudioTools/Communication/SPI/SPIAudio.h"
#include "AudioTools/Concurrency/RTOS.h"

AudioInfo info(44100, 2, 16);
BufferRTOS<uint8_t> buffer(10 * 1024);  // thread-safe: written and read in different tasks
SPIAudioSlave slave(buffer);
I2SStream out;
StreamCopy copier(out, slave);
Task spi_task("spi", 4096, 10, 0);

void setup() {
  SPIAudioSlaveConfig cfg;
  cfg.copyFrom(info);
  cfg.pin_mosi = 23;
  cfg.pin_miso = 19;
  cfg.pin_sclk = 18;
  cfg.pin_cs = 5;
  slave.addNotifyAudioChange(out);  // follow the format sent by the master
  slave.begin(cfg);

  auto icfg = out.defaultConfig(TX_MODE);
  icfg.copyFrom(info);
  out.begin(icfg);

  spi_task.begin([]() { slave.process(); });
}

void loop() { copier.copy(); }
```

The AudioInfo and the MIME type (`mimeType()`) sent by the master are available on the slave. There is no example in the library yet, so treat the sketches above as a starting point.

Field (`SPIAudioSlaveConfig`) | Default | Description
------------------------------|---------|------------
`pin_mosi`, `pin_miso`, `pin_sclk`, `pin_cs` | 23, 19, 18, 5 | the pins
`host`, `dma_chan` | SPI2_HOST, 1 | the SPI peripheral and DMA channel
`queue_size` | 4 | SPI transaction queue: increase for bursts
`max_command_payload` | 1024 | must be at least the `max_payload` of the master
`use_hw_slave` | true | use the ESP32 hardware slave driver

### Things to consider

- Keep the wires short and connect GND; reduce `clock_hz` if you get errors.
- The slave's buffer determines the latency: big enough to cover the jitter, small enough for the delay you accept.
