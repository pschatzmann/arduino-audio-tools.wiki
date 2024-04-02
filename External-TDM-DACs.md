Regular I2S DACs support only 2 channels. With [TDM](https://www.eeweb.com/tdm-audio-interface-a-tutorial/) we can get much __more channels__. However you need to use a microcontroller that supports TDM!

This is not yet supported by the AudioTools, but I am working on it. Please let me know if you want to help me...

## CS42448

The [CS42448 CODEC](https://statics.cirrus.com/pubs/proDatasheet/CS42448_F5.pdf) from Cirrus Logic provides six multi-bit analog-to-digital and __eight multi-bit digital-to-analog__ delta-sigma __converters__.The DAC is configured with the help of I2C.

<img src="https://pschatzmann.github.io/Resources/img/CS42448.jpg" width="500" />


 1  | 2   | 3   | 4  | 5  
----|-----|-----|----|----
 NC | SCL | SDA | NC | NC 
GND | NC  | NC  | 5V | NC 

&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Master Control

The SPI pins are provided via the Master Control. Unfortunatly the pins are not indicated, so I am documenting them here. SCL is on the colum 2 and SDAa on colum 3 of the first row, if you position the board so that the master control is on the top.

![image](https://github.com/pschatzmann/arduino-audio-tools/assets/2078916/0a2dbacc-0070-48f7-84ef-1537fb1d5444)

 
## AD1938

The [AD1938](https://www.analog.com/media/en/technical-documentation/data-sheets/ad1938.pdf) is a high performance, single-chip codec from Analog Devices, that provides four analog-to-digital converters (ADCs) with input and __eight digital-to-analog converters (DACs)__ with single-ended output.  An SPI port is included, allowing a microcontroller to adjust volume and many other parameters.

<img src="https://pschatzmann.github.io/Resources/img/AD1938.jpg" width="500" />

### Configuration
Unfortunately this board does not make the SPI pins available, but you can configure the device with the help of the SIP3:

![image](https://github.com/pschatzmann/arduino-audio-tools/assets/2078916/c222eaa4-156f-427c-8fd2-1b57ace2eb97)

To use DTM at 48000, just remove the bridge.

### Pinout

![image](https://github.com/pschatzmann/arduino-audio-tools/assets/2078916/1b693040-9544-433d-b11e-a604e3f328fb)

