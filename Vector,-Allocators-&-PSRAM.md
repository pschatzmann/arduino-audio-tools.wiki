### Arrays
The best way to allocate an Array of data in the [AudioTools](https://github.com/pschatzmann/arduino-audio-tools) is by using a [Vector](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_vector.html). E.g. ```Vector<int16_t> vector{100000};``` is allocating a vector of 100'000 2 byte signed integers.

### RAM and PSRAM

The ESP32 has a few hundred kilobytes of internal RAM, residing on the same die as the rest of the chip components. It can be insufficient for audio, so it has the ability to use up to 4 MB of external __PSRAM (Psuedostatic RAM)__ memory.

To use this you need to __activate__ PSRAM in the __Arduino Tools menu__. There is one small complication: it is __not available yet when global variables are defined__! The best way around this is to make sure that the allocation is done in the __Arduino setup__.


```C++
Vector<int16_t> vector{0};

void setup() {
    vector.resize(100000);
}
```



### Allocators in AudioTools

An Allocator defines how memory is allocated: You can define the __Allocator__ in the constructor of the Vector and if nothing is defined, we automatically use the __DefaultAllocator__ which is using PSRAM if possible and if this fails it resorts back to regular RAM. 

The following allocator objects have been predefined:

- DefaultAllocator (use PSRAM and RAM)
- DefaultAllocatorPSRAM (only use PSRAM)
- DefaultAllocatorRAM (only use RAM)

and you can create your own by implementing an subclass of [Allocator](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_allocator.html).

### Examples

Here are a couple of examples:
```C++
#include "AudioTools.h"

Vector<int16_t> vectorPSRAM{0}; // same as vectorPSRAM{0, DefaultAllocator};
Vector<int16_t> vectorRAM{10000}; // Allocation in RAM because PSRAM fails.
Vector<int16_t> vectorRAM1{10000, DefaultAllocatorRAM}; // allocation in RAM
Vector<int16_t> vectorRAM2{0, DefaultAllocatorRAM}; // allocation in RAM

void setup() {
  vectorPSRAM.resize(10000); // allocate data in PSRAM 
  vectorRAM2.resize(10000); // allocate data in RAM
}
```

### Final Thoughts

Since I am using the Vector class to allocate memory in all my other audio classes, PSRAM is automatically used, if activated and the resize() method is a flixible way to adjust the size to dynamic requirements.