# Boards with an I2S Audio Chip

You can use many boards or modules which are using __I2S__ based __audio codecs__ that need to be configured. In this case you usually have both a DAC and an ADC available which needs to be __configured via I2C__ before it can be used. 

The [I2SCodecStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_codec_stream.html) and [AudioBoardStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_board_stream.html) classes can used both as audio source and audio sink. The latter provides some additional button handling functionality. 

This project provides many [examples for the AudioKit](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit). But you can also use these examples with other boards. You would just need to change the device in the constructor.

Further information can be found in the [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver) project and the [corresponding wiki](https://github.com/pschatzmann/arduino-audio-driver/wiki).

__Dependencies:__ Details how to install the necessary driver library can be found in the arduino-audio-driver project as well.


## ESP32-A1S Based Audio Boards (AudioKit, Lyrat)
There are several __ESP32-A1S__ based Audio Boards: The __AI-Thinker AudioKit__ is a popular example, the __Espressif LyraT__ is another. 
The big advantage is that you don't need to bother about the wiring and you can just use the built in SD drive, microphone and amplifier.

<img src="https://pschatzmann.github.io/Resources/img/audio-toolkit.png" alt="Audio Kit" />

Example use:

```C++
#include "AudioTools.h"
#include "AudioLibs/I2SCodecStream.h"

I2SCodecStream i2s(LyratV43); // or LyratV42,AudioKitAC101,AudioKitEs8388V1,AudioKitEs8388V2

void setup() {
  // setup i2s and codec
  auto cfg = i2s.defaultConfig();
  cfg.sample_rate = 44100;
  cfg.bits_per_sample = 16;
  cfg.channels = 1;
  i2s.begin();
  // set volume
  i2s.setVolume(0.5);
}  

```
Just replace LyratV43 with the specific driver for your board if you don't use a Lyrat V4.3 board!

I do not recommend the AudioKit if you plan to use the aux input, since the microphones can't be switched off, due to a hardware bug. But it is perfect if you just want to output audio or input from the microphones. The Lyrat does not have this issue!

## ES8388 Audio Codec Module

<img src="https://pschatzmann.github.io/Resources/img/es8388.png" alt="ES8388" width="50%" />

There are no predefined pins, so you need to define them yourself:

```C++
#include "AudioTools.h"
#include "AudioLibs/I2SCodecStream.h"

I2SCodecStream i2s(GenericES8388); 

void setup() {
  // setup I2C
  Wire.begin();  

  // setup i2s and codec
  auto cfg = i2s.defaultConfig();
  cfg.sample_rate = 44100;
  cfg.bits_per_sample = 16;
  cfg.channels = 2;
  config.pin_bck = 14; // define your i2s pins
  config.pin_ws = 15;
  config.pin_data = 22;
  i2s.begin();

  // set volume
  i2s.setVolume(0.5);
}  

```


## WM8960 Audio Codec Modules

There are no predefined pins, so you need to define them yourself:

```C++
#include "AudioTools.h"
#include "AudioLibs/I2SCodecStream.h"

I2SCodecStream i2s(GenericWM8960); 

void setup() {
  // setup I2C
  Wire.begin();  

  // setup i2s and codec
  auto cfg = i2s.defaultConfig();
  cfg.sample_rate = 44100;
  cfg.bits_per_sample = 16;
  cfg.channels = 2;
  config.pin_bck = 14; // define your i2s pins
  config.pin_ws = 15;
  config.pin_data = 22;
  i2s.begin();

  // set volume
  i2s.setVolume(0.5);
}  
```

### PI WM8960 Hat 
<img src="https://pschatzmann.github.io/arduino-wm8960/docs/img/WM8960.jpeg" width="400" />


#### Pins
Func   | Module | Description
-------|--------|-----------------------------------
5V     | 5V	    | Power positive (5V power input)
GND	   | GND	| Power Ground
SDA	   | GPIO2 | I2C data input
SCL	   | GPIO3 | I2C clock Input
CLK	   | GPIO18	| I2S bit clock input
LRCLK  | GPIO19	| I2S frame clock input
DAC	   | GPIO21	| I2S serial data output
ADC	   | GPIO20	| I2S serial data input
Button | GPIO17	| Configurable Button

__Rasperry PI Zero Module Pins__

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/12/Screen-Shot-2022-12-21-at-12.06.52.png" width="200">

#### Connections
I suggest to use Wire.begin(19,21); to avoid any conflicts with the I2S pins used by the AudioTools:

Func   | Module     | e.g ESP32 
-------|------------|-----------------------------------
VCC    | 3.3V  	    | 3.3V
GND    | GND	    | GND
SDA    | GPIO 2/SDA | GPIO 19  
SCL    | GPIO 3/SCL | GPIO 21 
CLK    | GPIO 18    | GPIO 14
LRCLK  | GPIO 19    | GPIO 15
DAC    | GPIO 21    | GPIO 22
ADC    | GPIO 20    | GPIO 32
Button | GPIO 17    | -

### WM8960 Audio Board 

<img src="https://pschatzmann.github.io/arduino-wm8960/docs/img/wm8960-audio-board.jpeg" width="400" />

I suggest to use Wire.begin(19,21); to avoid any conflicts with the I2S pins used by the AudioTools:

Func   | Module     | e.g. ESP32
-------|------------|-----------------------------------
VCC    | 3.3V  	    | 
GND    | GND	    | GND
SDA    | SDA        | GPIO 19  
SCL    | SCL        | GPIO 21 
CLK    | CLK        | GPIO 14
LRCLK  | WS         | GPIO 15
DAC    | RXSDA      | GPIO 22
ADC    | TXSDA      | GPIO 32

## 2.8inch ESP32-S3 Display 

https://www.lcdwiki.com/images/d/d7/ES3C28P-03.png
<img src="https://www.lcdwiki.com/images/d/d7/ES3C28P-03.png" alt="2.8inch ESP32-S3 Display" width="300" />

<img src="https://raw.githubusercontent.com/pschatzmann/arduino-audio-tools/main/examples/examples-custom-boards/esp32-s3-240x320-lcd-display/image.png" alt="2.8inch ESP32-S3 Display" width="300" />

A cheap ESP32-S3 board (sold under several brand names, e.g. Hosyond - see [this reference](https://www.lcdwiki.com/2.8inch_ESP32-S3_Display)) that combines audio and a display on one PCB:

- 2.8", 240x320 ILI9341 SPI display with FT6336G capacitive touch
- ES8311 I2S audio codec + FM8002E speaker amp + on-board MEMS microphone
- microSD card slot, wired as 4-bit SDIO (`SD_MMC`), not SPI
- WS2812 RGB LED, battery voltage ADC, boot button, spare GPIO header
- 8MB PSRAM

Its pins are already defined as `ESP32S3HosyondDisplay` in [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver/blob/main/src/AudioBoards/ESP32S3HosyondDisplay.h), so audio just works with `AudioBoardStream`:

```C++
#include "AudioTools.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"

AudioInfo info(44100, 2, 16);
SineWaveGenerator<int16_t> sineWave;
GeneratedSoundStream<int16_t> sound(sineWave);
AudioBoardStream out(ESP32S3HosyondDisplay);
StreamCopy copier(out, sound);

void setup(void) {
  Serial.begin(115200);
  auto config = out.defaultConfig(TX_MODE);
  config.copyFrom(info);
  out.begin(config);
  out.setVolume(0.5f);
  sineWave.begin(info, N_B4);
}

void loop() { copier.copy(); }
```

#### Pins

Func                 | Pins
---------------------|----------------------------------------------------
LCD SPI              | CS=10, DC=46, SCK=12, MOSI=11, MISO=13, RST=shared with EN, BL=45
Touch I2C (FT6336G)  | SDA=16, SCL=15, RST=18, IRQ=17
Codec I2C (ES8311)   | SDA=16, SCL=15 (same bus as touch)
Codec I2S            | MCLK=4, BCK=5, WS=7, DOUT=8, DIN=6
PA enable (FM8002E)  | IO1, active low
SD (4-bit SDIO)      | SCK=38, CMD=40, D0=39, D1=41, D2=48, D3=47
RGB LED              | IO42 (WS2812-compatible)

Full example set (`audio-out`, `audio-in`, `sd-test`, `player-sdmmc`, `lcd-test`, `led-test`), all confirmed on real hardware, is at [examples/examples-custom-boards/esp32-s3-240x320-lcd-display](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-custom-boards/esp32-s3-240x320-lcd-display) - see that directory's README for board-specific gotchas (e.g. this board needs `CDCOnBoot=cdc` for `Serial` output to show up, and the ILI9341 panel needs display inversion enabled for correct colors).

# Boards using SPI

## VS1053 Audio Codec Modules

Not all Microcontrollers support I2S and many do not have enough memory or speed to do audio decoding. In this case you can use a __VS1053__ based module which can __decode Ogg Vorbis, MP3, AAC, WMA, FLAC and MIDI Audio__. The boards are using SPI and most boards provide also a built in SD drive.

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/08/vs1053.jpg" alt="VS1053 Board" width="400"/>


The [VS1053Stream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_v_s1053_stream.html) class can be used as audio sink and you can use any SD library to access the audio files.

Here are [some examples](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-vs1053).

__Dependencies:__ Details how to install the required HAL library can be found in the [arduino-vs1053 project](https://github.com/pschatzmann/arduino-vs1053.git) 

# Analog Boards
## ESP32 Arduino LVGL WIFI&Bluetooth Development Board 2.4inch LCD TFT Module

<img src="https://pschatzmann.github.io/Resources/img/s-l500.png" alt="ESP32" width="50%" />

This is a cool ESP32 based board that comes with

- a 2.4inch LCD TFT Module with capacitive touch 
- a built in mono amplifier
- a SD drive
- a multicolor LED

Just connect a speaker to the SPEAK pins and select the [AnalogAudioStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_analog_audio_stream.html) as output device!

The biggest drawback however is that there is __no PSRAM__!

