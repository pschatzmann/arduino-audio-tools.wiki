You can measure the data thurput with the help of the [MeauringStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_measuring_stream.html) class. This class can be used as final output or in a chain both on the input or output side!




By default the result is reported in __bytes per second__ if the frame size is not known and in __frames per second__  if it is defined.

If you know the total (e.g. file) size, this class can also be used to estimate the total or open processing time based on the actual progress. 

### As Final Output

The thruput speed (in frames per second) is logged to serial after every 10 reads or writes to io:

```C++

AudioInfo info(44100, 2, 16)
MeasuringStream io(10, Serial);

void setup() {
  out.begin(info);
}

```

### In a Processing Chain (on the Output Side)

The thruput speed (in frames per second) is logged to serial after every 10 reads or writes to io. The final data output goes to the File if you write data or the intput comes from the file if you read data from io.

```C++

AudioInfo info(44100, 2, 16)
File file
MeasuringStream io(file, 10, Serial);

void setup() {
  out.begin(info);
}

```

