The examples have been tested, but there can still be many reasons why you might fail.

Make sure that you use an __actual version of the Arduino core for your processor__. In Arduino you can check the version in the Tools -> Board Manager. For the ESP32 the current version is 3.1.1 and if you are still using 1.0.6 you are several years behind! 

Also make sure that you use the latest __version of all libraries__!

Quite often, total beginners __start with the most complicated sketch__ and they wonder what to do if something is not working!

I only can discourage you to do this: You need to __get to know the board__ and the __individual components first__.  The best way is to start with the easiest sketch possible and __test the input and the output and each processing step separately__: Only then you can be sure that things will work, if you put them together! 

So if __something is not working__, __take one step back__ and figure out how you can find the root cause of your problem. The most frequent errors are:
- Microcontrollers have only a __limited amount of RAM__: Verify that you are not running out of available RAM! You can try to use a processor with more RAM or with PSRAM.
- If your sketch does not fit into the available __program memory of an ESP32__ you just forgot to set a proper __partition scheme__ in the Arduino Tools menu!
- Audio processing is all about providing the __audio data fast enough__, so make sure that you don't have any processing steps that prevent this. Otherwise try to isolate the audio in it's [separate task](https://github.com/pschatzmann/arduino-audio-tools/wiki/Multicore-Processing). 
    - You forgot to change the __log level to Warning or Error__
    - You introduced some delays which causes the audio to underflow. You are pulling your own leg if you add print statements in the loop...

- __Wiring__ of the components does not correspond with the pins defined in the software.
- You are using __resources__ (pins, SPI, Wire) that is already used by the audio processing. E.g. the AudioKit uses SPI to communicate to the SD driver and Wire to setup the audio codec chip.
- the SD is not working because of the above or an improper formatting or you did not install the right library or you just use a file that does not exist.
- Wifi does not connect e.g. because of a wrong ssid, password or insufficient available RAM
- Your own sketch is inconsistent and you update variables that are not used
- You forgot to set up the audio component correctly

You can change the __log level__ to Info or even Debug, to see in detail what the application is doing.
Sometimes it can also be a bug in the library, that might have been corrected already, so try to use the latest version. Try to proof first that the basic functionality is working w/o my library!

In addition to keep the examples short and consise, I did not perform any error checking: However I strongly advice you to __check the result__ e.g. when calling begin() or copy() and handle the error cases properly.

## Audio Sink
To test the output I suggest that you start with a [sine generator that sends the output to the audio sink](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-stream/streams-generator-i2s/streams-generator-i2s.ino). Here you can experiment by
- changing the audio sink
- change the audio parameters: sample_rate, channels, bits_per_sample
- change the i2s format 
- etc

Please note that if you change the bits_per_sample to 32, you also need to change the relevant template parameters from <int16_t> to <int32_t> or bad things will happen!

## Audio Source
To test the input I suggest that you start with a [sketch that visualizes the audio waves](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-stream/streams-i2s-serial/streams-i2s-serial.ino): check if you get valid audio or just noise and get to know the parameters! I recommend to record a sine wave e.g. from [here](https://onlinetonegenerator.com/) and to display it on the Serial Monitor: you should see a sine wave there as well!

If you are unsure how sound wave should look like, you can find a picture in the introduction. You can also try out the built in WAV server, so you can listen to the sound on your PC.

Some microphones produce noise on one channel using 16 bits, that can be filtered out. But here again you need to look at the data to figure out on which channel you have the problem, and after applying the filter if it has been resolved! Above all check the available [WIKI documentation](https://github.com/pschatzmann/arduino-audio-tools/wiki/External-ADC) and look at the already answered issues/discussions. 


## Core Functionality
There are plenty of resources on the internet that teach you how to

- analyze the [exception trace](https://github.com/me-no-dev/EspExceptionDecoder): [Additional Info](https://www.pschatzmann.ch/home/2023/01/25/analyzing-esp32-exceptions/) 
- work with SD Cards and to read and write files
- use Wifi

And often there are also example sketches in Arduino that let you test the functionality.

If you are stuck: Google is your friend! 







