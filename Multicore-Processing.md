If you write more complex scenarios - e.g. updating a screen or processing user input without impacting the audio - you should consider moving work to a __separate task__. Then you need a __safe__ way to communicate data __between the tasks__.

This is no longer ESP32-only functionality: the `AudioTools/Concurrency` module provides a __portable set of C++ classes__ (Task, Mutex, buffers, queues) that automatically pick the right implementation for your target - __ESP32__, __STM32__ (with [STM32FreeRTOS](https://github.com/stm32duino/STM32FreeRTOS)), __RP2040__ (FreeRTOS or the native Pico SDK multicore queue), __Zephyr__, and even the __Desktop__ (Linux/Windows/OS X, via `std::thread`/`std::mutex`) - all behind the __same class names__.

## Enabling Concurrency

Just include
```C++
#include "AudioTools/Concurrency.h"
```
and the correct platform implementation is selected automatically (based on `ESP32`, `RP2040`, `IS_ZEPHYR`, `ARDUINO_ARCH_STM32` or `USE_STD_CONCURRENCY`). You don't need to (and should not) include the platform specific headers (`AudioTools/Concurrency/RTOS.h`, `.../Zephyr.h`, `.../RP2040.h`, `.../Desktop.h`) directly any more - the examples further down in the older revisions of this page did that, you can update them to just use `AudioTools/Concurrency.h` instead.

If you `#include <AudioTools.h>` the module is pulled in automatically as well, but only when `USE_CONCURRENCY` is defined. This happens automatically for __ESP32__; on other platforms (RP2040, STM32, Zephyr, Desktop) add `#define USE_CONCURRENCY` before the `AudioTools.h` include, or just `#include "AudioTools/Concurrency.h"` yourself.

## Platform Support

| Feature | ESP32 / STM32 | Zephyr | RP2040 | Desktop |
|---|---|---|---|---|
| [Task](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_task.html) | ✅ FreeRTOS task | ✅ Zephyr thread | ✅ if built with FreeRTOS, otherwise use the core1 `setup1()`/`loop1()` pattern (see below) | ✅ `std::thread` (needs `USE_CPP_TASK`) |
| Portable `Mutex` alias | ✅ FreeRTOS semaphore | ✅ Zephyr `k_mutex` | ✅ Pico SDK `mutex_t` (or FreeRTOS) | ✅ `std::mutex` (needs `USE_STD_CONCURRENCY`) |
| [SpinLock](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/Mutex.h) | ✅ | ✅ | ✅ | ✅ |
| `StreamBuffer` / [BufferRTOS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_buffer_r_t_o_s.html) | ✅ native stream buffer | ✅ (`BufferZephyr`) | ✅ (generic `BufferBlocking`) | ✅ (generic `BufferBlocking`) |
| Hardware multicore queue ([BufferRP2040](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/RP2040/BufferRP2040.h)) | - | - | ✅ (Pico SDK `queue_t`, core0/core1 safe) | - |
| [SynchronizedNBuffer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_synchronized_n_buffer_r_t_o_s_t.html) | ✅ | ✅ | not yet available | not yet available |
| [QueueRTOS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_queue_r_t_o_s.html) | ✅ | ✅ (`QueueZephyr`) | not yet available - use `SynchronizedQueue` instead | not yet available - use `SynchronizedQueue` instead |
| [SynchronizedBuffer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_synchronized_buffer.html) / SynchronizedQueue / [SynchronizedStream](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/SynchronizedStream.h) | ✅ | ✅ | ✅ | ✅ |
| Lock-free collections (see below) | ✅ | ✅ | ✅ | ✅ |

The classes covered are:

- [Task](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_task.html): a simple C++ class representing an RTOS/thread task, with the same API on every supported platform.
- [MutexBase](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_mutex_base.html) / `Mutex`: a common Mutex interface, with a real implementation selected per platform (FreeRTOS semaphore, Zephyr mutex, Pico SDK mutex, `std::mutex`) plus a portable [SpinLock](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/Mutex.h) busy-wait lock available everywhere.
- [LockGuard](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_lock_guard.html): a RAII class for managing any `MutexBase`.
- `StreamBuffer` (alias for [BufferRTOS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_buffer_r_t_o_s.html)/`BufferZephyr`/[BufferBlocking](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/BufferBlocking.h)): a thread-safe, blocking ring buffer using the [BaseBuffer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_base_buffer.html) API - backed by a native FreeRTOS/Zephyr stream buffer where available, and by a generic Mutex + polling implementation elsewhere.
- [SynchronizedNBuffer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_synchronized_n_buffer_r_t_o_s_t.html): a thread-safe NBuffer (ESP32/STM32 and Zephyr only, for now).
- [SynchronizedBuffer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_synchronized_buffer.html): wraps any `BaseBuffer` implementation (e.g. `RingBuffer`, `NBuffer`) to make it thread-safe.
- [SynchronizedStream](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/SynchronizedStream.h): wraps any Arduino `Stream` to make read/write calls thread-safe (must be included explicitly).
- [SynchronizedQueue](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/SynchronizedQueue.h): a thread-safe FIFO queue based on a `List`, parameterized with any `MutexBase` implementation.
- [QueueRTOS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_queue_r_t_o_s.html) / `QueueZephyr`: the native RTOS/Zephyr queue API, if you want to communicate between tasks without going through a buffer.
- Lock-free collections: [QueueLockFree](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/LockFree/QueueLockFree.h) (MPMC queue), [ListLockFree](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/LockFree/ListLockFree.h) and [RingBufferSPSC](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/LockFree/RingBufferSPSC.h) (single-producer/single-consumer) - no Mutex at all, just `std::atomic`; include with `AudioTools/Concurrency/LockFree.h`. Use these when you want the lowest possible latency between exactly one writer and one reader (e.g. an ISR filling a buffer that the main loop drains).
- [AudioPlayerThreadSafe](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/AudioPlayerThreadSafe.h): a lock-free wrapper around `AudioPlayer` that lets you drive playback (`begin`, `next`, `setVolume`, ...) from any task via a command queue, without a Mutex (must be included explicitly: `AudioTools/Concurrency/AudioPlayerThreadSafe.h`).

You can use any of the buffers above in a [QueueStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_queue_stream.html) to use them as copy source and copy target.

## Task
If your processor supports FreeRTOS, or you build for Zephyr or the Desktop, you can start multiple tasks with the same API:
```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency.h"

Task task("write", 3000, 10, 0);
void method(){}
task.begin(method);
```
`stackSizeWords`, `priority` and `core` are interpreted per platform (and simply ignored on the Desktop, where every `Task` is a `std::thread`) - see the [Task](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/RTOS/Task.h) header for the platform-specific caveats.

### RP2040 without FreeRTOS

If you build for RP2040 without FreeRTOS, there is no `Task` class - use the Arduino-Pico core's own `setup1()`/`loop1()` to run code on core 1, and exchange data with core 0 through a [BufferRP2040](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/Concurrency/RP2040/BufferRP2040.h) (a lock-free, IRQ-safe queue built on the Pico SDK's hardware `queue_t`) or a `StreamBuffer`/`SynchronizedBuffer`.

## Portable Mutex & SpinLock

`audio_tools::Mutex` always resolves to a real, blocking Mutex implementation for your platform, so the same code works everywhere:
```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency.h"

audio_tools::Mutex mutex;
mutex.lock();
mutex.unlock();
```
If you'd rather avoid blocking on a scheduler primitive - e.g. very short critical sections, or before a scheduler exists - use `SpinLock` instead, a busy-wait lock based on `std::atomic<bool>` that is available on every platform:
```C++
audio_tools::SpinLock mutex;
```
Both implement the same [MutexBase](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_mutex_base.html) interface, so they can be used interchangeably with `LockGuard`, `SynchronizedBuffer`, `SynchronizedStream` and `SynchronizedQueue`.

## StreamBuffer

On ESP32/STM32 it is much more efficient to use a native FreeRTOS StreamBuffer; Zephyr and RP2040-without-FreeRTOS/Desktop get an equivalent, API-compatible implementation. Just write the data with __writeArray()__ on one Task and read it back with __readArray()__ from another task - it's the same API you'd use with any other class based on [BaseBuffer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_base_buffer.html).

```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency.h"

StreamBuffer<int16_t> buffer(2048, 512);
```
(`StreamBuffer` is just a portable alias - you can keep using `BufferRTOS<T>` directly if you prefer, it resolves to the same class.)

In my test sketch on ESP32 I was measuring a throughput of 36.57-37.93 Mbytes per second.

## SynchronizedNBuffer

On ESP32/STM32 and Zephyr, NBuffer has been extended to use a native RTOS queue to manage the allocated buffers.

```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency.h"

SynchronizedNBuffer<int16_t> buffer(2048, 512);
```

## SynchronizedBuffer

Here is an example how to use the SynchronizedBuffer class - available on __every__ platform. Just wrap one of the existing buffer classes with a `Mutex`. Here is an example of a thread-safe __Double Buffer__:

```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency.h"

audio_tools::Mutex mutex;
NBuffer<int16_t> nbuffer(512,2);
SynchronizedBuffer<int16_t> buffer(nbuffer, mutex);
```
In my test sketch this was giving a throughput of only 1.68 Mbytes per second.

Here is a thread-safe __RingBuffer__
```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency.h"

audio_tools::Mutex mutex;
RingBuffer<int16_t> nbuffer(512*4);
SynchronizedBuffer<int16_t> buffer(nbuffer, mutex);
```
and I was measuring 2.35 Mbytes per second.

## SynchronizedStream

If you need thread-safe access to an Arduino `Stream` (rather than a `BaseBuffer`), wrap it with `SynchronizedStream` - it buffers reads/writes internally and only takes the Mutex when the internal buffer needs to be flushed to/from the underlying stream:

```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency/SynchronizedStream.h"

audio_tools::Mutex mutex;
SynchronizedStream safeStream(someStream, mutex);
```

## Lock-Free Alternatives

If you have exactly __one producer and one consumer__ (e.g. an I2S/USB ISR filling a buffer that the main loop drains, or a second RP2040 core), you can skip the Mutex entirely and use a lock-free collection instead - available on every platform since they only rely on `std::atomic`:

```C++
#include "AudioTools.h"
#include "AudioTools/Concurrency/LockFree.h"

RingBufferSPSC<int16_t> buffer(2048);  // single producer / single consumer
QueueLockFree<int16_t> queue(64);      // multi producer / multi consumer
```

`RingBufferSPSC` is the fastest option when your access pattern really is SPSC; use `QueueLockFree` if you have more than one writer or reader. `ListLockFree` provides a lock-free doubly-linked list for less latency-critical bookkeeping.

## Audio Tasks: A Basic Example

Usually it is good enough to just move the __copy operation to a separate task__, so that we can use the Arduino loop w/o impacting any audio.

In the following example we just decode the mp3 from an URL and send the output to I2S in a separate task.

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/Concurrency.h"

URLStream url("ssid","password");  // or replace with ICYStream to get metadata
AudioBoardStream i2s(AudioKitEs8388V1); // final output of decoded stream
EncodedAudioStream dec(&i2s, new MP3DecoderHelix()); // Decoding stream
StreamCopy copier(dec, url); // copy url to decoder
Task task("mp3-copy", 10000, 1, 0);

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  // setup i2s
  auto config = i2s.defaultConfig(TX_MODE);
  i2s.begin(config);

  // setup I2S based on sampling rate provided by decoder
  dec.begin();

  // mp3 radio
  url.begin("http://stream.srg-ssr.ch/m/rsj/mp3_128","audio/mp3");

  // start copy task
  task.begin([](){copier.copy();});
}

void loop(){
  delay(1000);
  Serial.println("ping...");
}

```
Please note that in this scenario the loop processing can still starve the audio task if you execute some long lasting operations that do not yield: in this case add some short delay() calls (to your loop process), to yield control to the audio task!  

## Audio Tasks: An Extended Example

Here is a maximum example where we use a separate __task to generate the audio__ and a __task to output the audio__. Both tasks __communicate via a queue__ that is created from a synchronized buffer implementation. 

Both tasks can use a StreamCopy to manage the data copying so they just need to call the copy operation. Because this is quite short we do not write separate methods, but just implement this with the help of a lambda expression!

We still have the Arduino loop task available for other processing!

```C++
#include "AudioTools.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/Concurrency.h"

AudioInfo info(48000, 2, 16);
// source and sink
SineWaveGenerator<int16_t> sineWave(32000);               
GeneratedSoundStream<int16_t> sound(sineWave); 
AudioBoardStream out(AudioKitEs8388V1);
// queue
StreamBuffer<uint8_t> buffer(1024 * 10);
QueueStream<uint8_t> queue(buffer);
// copy
StreamCopy copierSource(queue, sound);                            
StreamCopy copierSink(out, queue);                            
// tasks
Task writeTask("write", 3000, 10, 0);
Task readTask("read", 3000, 10, 1);

void setup() {
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Warning);

  // start Queue
  queue.begin();

  // start I2S Output
  Serial.println("starting I2S...");
  auto config = out.defaultConfig(TX_MODE);
  config.copyFrom(info); 
  out.begin(config);

  // Setup sine wave Data Source
  sineWave.begin(info, N_B4);
  Serial.println("started...");

  // Start audio tasks
  writeTask.begin([]() {
    copierSource.copy();
  });

  readTask.begin([]() {
    copierSink.copy();
  });

  Serial.println("started...");

}

void loop() { delay(1000); }
```

## Testing on the Desktop

Because the Mutex, Task and StreamBuffer classes are also implemented on top of `std::thread`/`std::mutex`, the examples above compile and run unchanged on Linux/Windows/OS X too - see [Running an Audio Sketch on the Desktop](https://github.com/pschatzmann/arduino-audio-tools/wiki/Running-an-Audio-Sketch-on-the-Desktop) for how to set up the build. `USE_STD_CONCURRENCY` and `USE_CPP_TASK` are already defined for you by the desktop build profiles (`IS_DESKTOP`, `IS_MIN_DESKTOP`, `IS_DESKTOP_WITH_TIME_ONLY`) in [desktop.h](https://github.com/pschatzmann/arduino-audio-tools/blob/main/src/AudioTools/PlatformConfig/desktop.h) - you only need to add `#define USE_CONCURRENCY` yourself before `#include <AudioTools.h>` (or just `#include "AudioTools/Concurrency.h"` directly), since that gate is not turned on automatically outside of ESP32.

## Further Examples

- [SynchronizedBufferRTOS](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-basic-api/base-SynchronizedBufferRTOS/base-SynchronizedBufferRTOS.ino)
- [mp3-SynchronizedBufferRTOS](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/tests/performance/mp3-SynchronizedBufferRTOS/mp3-SynchronizedBufferRTOS.ino)
- [Concurrency Tests](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/tests/concurrency)

## Summary

I am providing the most important multi core functionality as portable C++ classes that work the same way across ESP32, STM32, Zephyr, RP2040 and the Desktop. Alternatively, on ESP32 you can also __use__ the [arduino-freertos-addons](https://github.com/pschatzmann/arduino-freertos-addons) project, which provides all the FreeRTOS functionality you need in an elegant way - just read the Readme of the project. And of course you can always use the official [FreeRTOS C API](https://www.freertos.org/api.html) or the native Zephyr/Pico SDK APIs directly.
