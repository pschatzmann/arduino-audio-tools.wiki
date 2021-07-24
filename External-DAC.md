The best sound quality can be achieved with an external DAC. Here is a quick overview of the most popular breakout boards that can be found. The framework uses the following default pins:

- bck_io_num = 26
- ws_io_num = 25
- data_out_num = 22


### Pcm5102-Dac-Decoder

![](https://www.pschatzmann.ch/wp-content/uploads/2020/03/Pcm5102-Dac-Decoder-I2S-Player-Assembled-Board-32Bit-384K-Beyond-Es9023-Pcm1794-For-Raspberry-Pi.jpg)

This DAC is very easy to use: Just connect the 3 I2S pins and the power and everything works as expected, w/o changing the configuration!

DAC  |	ESP32
-----|----------------
BCK  |	BCK (GPIO26)
DATA |	OUT (GPIO22)
WS   |	WS (GPIO25)
GND  |	GND
GND  |	GND
VDD  |	5V


### Adafuit / UDA1334A Breakout Board
![](https://www.pschatzmann.ch/wp-content/uploads/2021/07/3678-00.jpeg)

It seems that most DACs from Adafruit have a different byte order then what the ESP32 expects and therefore you need to indicate the communication format as I2S_COMM_FORMAT_I2S_LSB: 
```
    static const i2s_config_t i2s_config = {
         .mode = (i2s_mode_t) (I2S_MODE_MASTER | I2S_MODE_TX),
         .sample_rate = 41000,
         .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
         .channel_format = I2S_CHANNEL_FMT_RIGHT_LEFT,
         .communication_format = (i2s_comm_format_t) (I2S_COMM_FORMAT_I2S | I2S_COMM_FORMAT_I2S_LSB),
         .intr_alloc_flags = 0, // default interrupt priority
         .dma_buf_count = 8,
         .dma_buf_len = 64,
         .use_apll = false
    };
    a2dp_sink.set_i2s_config(i2s_config);
```
DAC  |	ESP32
-----|----------------
VIN  |	5V
GND  |	GND
WSEL |	WS (GPIO25)
DIN  |	OUT (GPIO22)
BCLK |	BCK (GPIO26)



### 24-bit PCM5102 PCM5102A Stereo DAC Digital-to-analog Converter PLL Voice Module pHAT
![](https://camo.githubusercontent.com/32b39f1dbbc0185d779de29d0aa3b94579e4004c7b6a9c32d7244de4ac762ef6/68747470733a2f2f7073636861747a6d616e6e2e6769746875622e696f2f61726475696e6f2d617564696f2d746f6f6c732f7265736f75726365732f6461632e6a706567)

I was struggeling quite a big to have this one working, because it needs some additional connections:

DAC  |	ESP32
-----|----------------
VDD  |	5V
GND  |	GND
SD   |	OUT (GPIO22)
L/R  |	GND
WS   |	WS (GPIO25)
SCK  |	BCK (GPIO26)
FMT  |	GND
XSMT |	3V (or another GPIO PIN which is set to high)

- DEMP - De-emphasis control for 44.1kHz sampling rate(1): Off (Low) / On (High)
- FLT - Filter select : Normal latency (Low) / Low latency (High)
- SCK - System clock input (probably SCL on your board).
- FMT - Audio format selection : I2S (Low) / Left justified (High)
- XSMT - Soft mute control(1): Soft mute (Low) / soft un-mute (High)


### 32 bit DAC

There are some rare high end DACs which only support 32 bit data! The logic has been extended so that you can indicate 32 bit in the i2s_config.

```
    static const i2s_config_t i2s_config = {
        .mode = (i2s_mode_t) (I2S_MODE_MASTER | I2S_MODE_TX),
        .sample_rate = 44100, // corrected by info from bluetooth
        .bits_per_sample = (i2s_bits_per_sample_t) 32, /* the A2DP 16 bits will be expanded to 32 bits */
        .channel_format = I2S_CHANNEL_FMT_RIGHT_LEFT,
        .communication_format = I2S_COMM_FORMAT_I2S_MSB,
        .intr_alloc_flags = 0, // default interrupt priority
        .dma_buf_count = 8,
        .dma_buf_len = 64,
        .use_apll = false
    };

    a2dp_sink.set_i2s_config(i2s_config);
```