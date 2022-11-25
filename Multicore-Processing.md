So far I never needed to use any of the __ESP32 multicore functionality__ because all the examples are very simple and everything is fitting on a single core. However if you write some more complex scenarios which are e.g. updating a screen, process user input w/o impacting the audio, you should consider to use __multiple tasks__. Then you need to use a __save__ way to communicate data __between the tasks__.

In this case I __strongly recommend__ to use the [arduino-freertos-addons](https://github.com/pschatzmann/arduino-freertos-addons) which provides all the functionality you need in an elegant way: Just read the Readme of the project.

Unfortunately a StreamBuffer was missing and I wanted to have a platform independent solution, so I have added some additional functionality to my audio-tools:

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
In my test sketch I was measuring a thruput of 36.57-37.93 Mbytes per second.

## SynchronizedBuffer

Here is an example how to use the SynchronizedBuffer class. Just wrap one of the existing buffer classes. Here is an example of a thread-save  __Double Buffer__:

```
#include "AudioLibs/SynchronizedBuffer.h"

audio_tools::Mutex mutex;
NBuffer<int16_t> nbuffer(512,2);
SynchronizedBuffer<int16_t> buffer(nbuffer, mutex);

```
In my test sketch this was giving a thuput of only 1.68 Mbytes per second.

Here is a thread-save __RingBuffer__
```
#include "AudioLibs/SynchronizedBuffer.h"

audio_tools::Mutex mutex;
RingBuffer<int16_t> nbuffer(512*4);
SynchronizedBuffer<int16_t> buffer(nbuffer, mutex);

```
and I was measuring 2.35 Mbytes per second.


## Examples

- [SynchronizedBufferRTOS](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-basic-api/base-SynchronizedBufferRTOS/base-SynchronizedBufferRTOS.ino)
- [Tests](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/tests/concurrency)

