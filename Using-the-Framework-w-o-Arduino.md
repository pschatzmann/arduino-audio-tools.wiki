I created an experimental feature whichs support the use of this framework w/o the Arduino API. So you can use it w.g. in a STM32 Cube IDE for STM32 programs.

Just compile your program after adding this library e.g. with the help of cmake.

When you compile just make sure that the preprocessor variable ARDUINO is __not defined__!

The linker will notifiy you about the missing methods that you need to implement: They are declared in AudioLibs/NoArduino.h. Most likely you just need to provide:

- delay()
- HardwareSerial:: write(const uint8_t *buffer, size_t size);
- millis()
