We support the use of this framework w/o the Arduino API. So you can use it e.g. 

- with a __STM32 Cube IDE__ for STM32 programs
- __Espressif IDF__
- use it with __Jupyter__ in the xeus-cling kernel

## Overview 

Just compile your program after adding this library e.g. with the help of cmake and make sure that the preprocessor variable ARDUINO is __not defined__!

The linker will notifiy you about any missing methods that you need to implement: They are declared in AudioLibs/NoArduino.h. Most likely you just need to provide:

- delay() - pause in milliseconds
- HardwareSerial:: write(const uint8_t *buffer, size_t size) - for the output of the logger
- millis() - milliseconds since start

## Jupyter

In my AudioTools I have quite a few sound effects and it is a challange to test them all. In order to make my life a little bit easier I decided to make my framework usable in [Jupyterlab](https://jupyter.org/).

[xeus-cling](https://github.com/jupyter-xeus/xeus-cling) is a Jupyter kernel for C++ based on the C++ interpreter cling and the native implementation of the Jupyter protocol xeus. So we can use the AudioTools directly in Jupyterlab with Xeus/Cling!


Further info can be found [here](https://nbviewer.org/github/pschatzmann/arduino-audio-tools/blob/main/jupyter/Jupyter.ipynb)


