I created an experimental feature to which support the use of this framework w/o the Arduino API. So you can use it w.g. in a STM32 Cube IDE for STM32 programs.

Just compile your program adding by adding this library e.g. with the help of cmake.

The linker will notifiy you about the missing functions that you need to implement: They are declared in AudioLibs/NoArduino.h. Most likely you just need to provide the following:

- delay()
- millis()
- HardwareSerial:: write(uint8_t);
- HardwareSerial:: write(const uint8_t *buffer, size_t size);
