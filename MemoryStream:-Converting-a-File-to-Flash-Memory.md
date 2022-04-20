An audio file (raw audio, wav, mp3, etc) can be stored as array in flash memory. 
We can then use the [MemoryStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_memory_stream.html) class as a source to read the data.

You can convert the original file to a c file with the __xxd__ tool. 

e.g. with "xxd -i file_example_WAV_1MG.raw file_example_WAV_1MG.c"

After you generated the file you need to add the const qualifier to the generated array definition. E.g 
```
const unsigned char file_example_WAV_1MG_raw[] = {
```
to make sure that the data is ending up in PROGMEM.

You also might want to __compile__ with the Partition Scheme: Huge App!

Here are some examples:
- [streams-memory_raw-i2s](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_raw-i2s)
- [streams-memory_wav-pwm](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_wav-pwm)
- [streams-memory_mp3-analog](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3-analog)
- [streams-memory_mp3_short-i2s](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-stream/streams-memory_mp3_short-i2s)
