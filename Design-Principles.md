This project is guided by the following goals:

- Use a __Header only__ implementation (so that there is no need for any compiled static or dynamic library). 
- Use base concept of Arduino __Streams__ to read and write Audio Data, so that we can easily use the existing Arduino classes as input or output
- Provide a comprehensive and complete set of audio related functionality
- Separate between __Core Audio Functionality__ and __Extended Functionality__
  - Provide __all core classes__ by importing __"AudioTools.h"__: 
  - Extended functionality which e.g. relies on __external libraries__ needs to be imported separately:
    - AudioTools/[AudioCodecs](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/AudioCodecs)
    - AudioTools/[AudioLibs](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/AudioLibs)
    - AudioTools/[Disk](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/Disk)
    - AudioTools/[Communication](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/Communication)
    - AudioTools/[Concurrency](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioTools/Concurrency)

- Just adding an #include "AudioTools.h" should not impact the program storage and global variables! To speed up the compile time, you can use #include "AudioToolsConfig.h" instead which does not automatically include any functionality.
- Separate between __basic API__ (e.g I2SStream) and __platform specific driver classes__:  Platform specific differences are handled in __AudioConfig.h__ where you can configure, activate or deactivate specific functionality.
- Try to be as platform independent as possible: 
  - If compiled outside of Arduino use our own Stream and Print implementation
  - __Avoid__ any other __Arduino__ or C++ __data structures__ that might not be available in all platforms (e.g. Arduino String, c++ string)
  - Use the AudioConfig.h to define global parameters and platform specific differences
- Support __cmake__ so that software can be built on the desktop and other platforms
- This library uses __RAII__: the objects should usually clean up themselves w/o the need to call end() when they leave the scope. This has not been rigorously tested with all the classes, so let me now if you find a bug. Be careful with objects from outside of this framework: e.g. File does not implement RAII so you need to call close to prevent a memory leak!