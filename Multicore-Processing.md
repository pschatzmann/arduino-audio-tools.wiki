So far I never needed to use any of the __ESP32 multicore functionality__ because all the examples are very simple and everything is fitting on a single core. However if you write some more complex scenarios which are e.g. updating a screen, process user input w/o impacting the audio, you should consider to use __multiple tasks__. Then you need to use a __save__ way to communicate data __between the tasks__.

In this case I __strongly recommend__ to use the [arduino-freertos-addons](https://github.com/pschatzmann/arduino-freertos-addons) which provides all the functionality you need in an elegant way: Just read the Readme of the project.

However this only works on Microcontrollers using FreeRTOS (e.g. the ESP32). However I wanted to have a more generic solution and a StreamBuffer was missing in that library, so I added some additional functionality to my framework:

- [SynchronizedBufferRTOS](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_synchronized_buffer_r_t_o_s.html): a FreeRTOS StreamBuffer implementation using the BaseBuffer API
- [Mutex](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_mutex.html): with different implementations per platform.
- [LockGuard](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_lock_guard.html): a RAII class for managing the Mutex
- [SynchronizedBuffer](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_synchronized_buffer.html): which allows you to use any BaseBuffer implementation in a save way

## SynchronizedBufferRTOS

If you use an ESP32, it is much more efficient to use a FreeRTOS StreamBuffer. Just write the data with __writeArray()__ on one Task and read it back with __readArry()__ from the other task. It is the same API you would use with any other class which is based on [BaseBuffer](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_base_buffer.html)

```
#include "AudioLibs/SynchronizedBuffer.h"

SynchronizedBufferRTOS<int16_t> buffer(2048, 512);

```

## SynchronizedBuffer

Here is an example how to use the SynchronizedBuffer class. Just wrap one of the existing buffer classes. Here is an example of a thread-save  __Double Buffer__:

```
#include "AudioLibs/SynchronizedBuffer.h"

audio_tools::Mutex mutex;
NBuffer<int16_t> nbuffer(512,2);
SynchronizedBuffer<int16_t> buffer(nbuffer, mutex);

```
or a thread-save __RingBuffer__
```
#include "AudioLibs/SynchronizedBuffer.h"

audio_tools::Mutex mutex;
RingBuffer<int16_t> nbuffer(512*4);
SynchronizedBuffer<int16_t> buffer(nbuffer, mutex);

```
## Examples

- [SynchronizedBufferRTOS](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-basic-api/base-SynchronizedBufferRTOS/base-SynchronizedBufferRTOS.ino)
- [Tests](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/tests/concurrency)

