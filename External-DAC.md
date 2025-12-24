The best sound quality can be achieved with an external digital to analog converter. Here is a quick overview of the most popular I2S DAC breakout boards that can be found. 

## I2S DAC

### I2S Pins

The default pins are defined for each microcontroller architecture in the [AudioToolsConfig.h](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioToolsConfig.h). 

The framework uses e.g. the following default pins for an ESP32:

- PIN_I2S_BCK = 14
- PIN_I2S_WS = 15
- PIN_I2S_DATA_OUT = 22
- PIN_I2S_MCK = -1

So the output goes to GPIO 14, 15 and 22. Please double check the actual settings in [AudioConfig.h](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioConfig.h) for your Processor. There you can also modify the pins and other settings that will apply to all your sketches. You can also configure I2S in your individual sketch. The available settings are __processor specific__, so [consult the documentation](https://pschatzmann.github.io/arduino-audio-tools/group__platform.html).

The Master Clock pin is usually not needed for DACs.

__Recommendation:__ I recommend to define the pins and other settings in your sketch!
 

```C++
  auto config = i2sStream.defaultConfig(TX_MODE);
  config.pin_bck = 14;
  config.pin_ws = 15;
  config.pin_data = 22;
  // config.pin_mck = 0; // optional master clock pin
  // config.i2s_format = I2S_STD_FORMAT; // default format
  // config.is_master = true; // default esp32 is master

  i2sStream.begin(config);

```
Use TX_MODE if you want to transmit (write) audio data from the processor to the external DAC. With RXTX_MODE you can receive and transmit at the same time if you have a audio codec chip that supports this function (see chapter Audio Boards). If you don't specify anything RXTX_MODE is used.

### PCM5102-DAC-Decoder

<img src="https://www.pschatzmann.ch/wp-content/uploads/2020/03/Pcm5102-Dac-Decoder-I2S-Player-Assembled-Board-32Bit-384K-Beyond-Es9023-Pcm1794-For-Raspberry-Pi.jpg" width="400" />


This DAC is very easy to use: Just connect the 3 I2S pins and the power and everything works as expected, w/o changing the configuration!

DAC  |	ESP32        | RP2040
-----|---------------|----------
BCK  |	BCK (GPIO14) | GPIO26
DATA |	OUT (GPIO22) | GPIO28
WS   |	WS (GPIO15)  | GPIO27
GND  |	GND          | GND
GND  |	GND          | GND
VDD  |	5V           | VBUS




### Adafuit / UDA1334A Breakout Board

<img src="https://cdn-learn.adafruit.com/guides/cropped_images/000/001/837/medium640/thm.jpg" width="300" />

It seems that most DACs from Adafruit have a different byte order then what the ESP32 expects and therefore you need to indicate the communication format as I2S_LSB: 
```
  auto config = i2sStream.defaultConfig(TX_MODE);
  config.i2s_format = I2S_LSB_FORMAT;
  i2sStream.begin(config);

```
DAC  |	ESP32        | RP2040
-----|---------------|----------
VIN  |	5V           | VBUS
GND  |	GND          | GND
WSEL |	WS (GPIO14)  | GPIO27
DIN  |	OUT (GPIO22) | GPIO28
BCLK |	BCK (GPIO15) | GPIO26


### 24-bit PCM5102 PCM5102A Stereo DAC Digital-to-analog Converter PLL Voice Module pHAT
<img src="https://pschatzmann.github.io/Resources/img/PCM5102.jpeg" width="300" />


I was struggling quite a big to have this one working, because it needs some additional connections:

DAC  |	ESP32         | RP2040
-----|----------------|-----------
VCC  |	5V            |  VBUS
GND  |	GND           |  GND
BCK  |	BCK GPIO14    |  GPIO26
DIN  |	OUT GPIO22    |  GPIO28
LCK  |	WS GPIO15     |  GPIO27 
FMT  |	GND           |  GND
XMT  |	3V (**)       |  3V3

- **  - or another GPIO PIN which is set to high
- DMP - De-emphasis control for 44.1kHz sampling rate(1): Off (Low) / On (High)
- FLT - Filter select : Normal latency (Low) / Low latency (High)
- SCL - System clock input (probably SCL on your board).
- FMT - Audio format selection : I2S (Low) / Left justified (High)
- XMT - Soft mute control(1): Soft mute (Low) / soft un-mute (High)

### HiLetgo PCM5102 I2S IIS Lossless Digital Audio DAC Decoder

<img src="https://m.media-amazon.com/images/I/61PIfWJbQ0L._SL1100_.jpg" width="300" />

The version that I was testing was very easy to use: Just connect the 3 I2S pins and the power and everything works as expected, w/o changing the configuration!  SCK to ground seems to reduce noise.

DAC  |	ESP32         |  RP2040
-----|----------------|------------
SCK* |	GND / MCK     |  GND / MCK
BCK  |	BCK (GPIO14)  |  GPIO26
DIN  |	OUT (GPIO22)  |  GPIO28
LCK  |	WS (GPIO15)   |  GPIO27
GND  |	GND           |  GND
VIN  |	5V            |  VBUS

Solder Bridges:

- H1L: FLT - Filter select : Normal latency (Low) / Low latency (High)
- H2L: DEMP - De-emphasis control for 44.1kHz sampling rate: Off (Low) / On (High)
- H3L: XSMT - Soft mute control: Soft mute (Low) / soft un-mute (High)
- H4L: FMT - Audio format selection : I2S (Low) / Left justified (High)

Normally it's working w/o any soldering! However if you encounter any issues I suggest that you try connect the solder bridges FLT:Low, DEMP: Low, __XSMT: High__, FMT: Low (or add some additional connections to these pins). I also recommend to double check the polarity of H and L [because of this](https://github.com/pschatzmann/arduino-audio-tools/discussions/1806).

*SCK: Master Clock: The technical sheet describes that this should be connected to low if you do not provide an external master clock signal. If this is not working try to leave it floating or pull it high.

### ES9018k2m

<img src="https://pschatzmann.github.io/Resources/img/es9018k2m.jpg" width="300" />

This module is sold as high end HIFI DAC.(e.g. to be used with a Rasperry PI).

DAC  |	ESP32         |  RP2040
-----|----------------|------------
GND  |	GND           |  GND
5V   |	5V            |  VBUS
BCK  |	BCK (GPIO14)  |  GPIO26
LRCK |	WS (GPIO15)   |  GPIO27
DATA |	OUT (GPIO22)  |  GPIO28
MCLK |	- |  -

The masterclock is optional and does not need to be connected.

This DAC is quite __difficult to use__ because it does not support the output of 16 bit samples. You need to resample your output to use 32 bits e.g. with the help of a NumberFormatConverterStream:

```C++
I2SStream i2s; // final output of decoded stream
NumberFormatConverterStream fc(i2s); // write the 16bit data to fc
// conigure 16 -> 32 bit
fc.begin(16, 32);
```

It's a pity that this module does not provide any I2C pins which would allow to configure the es9018.

## I2S DAC & Amplifier Boards

### I2S 3W Class D Amplifier Breakout - MAX98357A

<img src="https://pschatzmann.github.io/Resources/img/MAX98357A-CN.jpeg" width="300" />

This module provides an I2S DAC with a mono amplifier and you just need to connect a speaker. 
```
  auto config = i2sStream.defaultConfig(TX_MODE);
  // config.i2s_format = I2S_STD_FORMAT;
  i2sStream.begin(config);

```
DAC   |	ESP32         |  RP2040
----- |---------------|----------
VIN   |	5V (or 3.3V)  | VBUS 
GND   |	GND           | GND
LRC   |	WS (GPIO14)   | GPIO27
BCLK  |	BCK (GPIO15)  | GPIO26
DIN   |	OUT (GPIO22)  | GPIO28


### Adafuit / I2S 3W Class D Amplifier Breakout - MAX98357A

<img src="https://pschatzmann.github.io/Resources/img/MAX98357A.jpg" width="300" />

It seems that most DACs from Adafruit have a different byte order then what the ESP32 expects and therefore you need to indicate the communication format as I2S_LSB: 
```
  auto config = i2sStream.defaultConfig(TX_MODE);
  config.i2s_format = I2S_LSB_FORMAT;
  i2sStream.begin(config);

```
DAC   |	ESP32         |  RP2040
----- |---------------|----------
VIN   |	5V (or 3.3V)  | VBUS 
GND   |	GND           | GND
LRC   |	WS (GPIO14)   | GPIO27
BCLK  |	BCK (GPIO15)  | GPIO26
DIN   |	OUT (GPIO22)  | GPIO28


## Audio Boards

See the [next chapter](https://github.com/pschatzmann/arduino-audio-tools/wiki/Audio-Boards)


