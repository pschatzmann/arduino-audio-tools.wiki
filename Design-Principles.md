This project is guided by the following goals:

- Use a __Header only__ implementation (so that there is no need for any compiled static or dynamic library). 
- Use base concept of Arduino __Streams__ to read and write Audio Data, so that we can easily use the existing Arduino classes as input or output
- Provide a comprehensive and complete set of audio related functionality
- Separate between __Core Audio Functionality__ and __Extended Functionality__
  - Provide __all core classes__ by importing __"AudioTools.h"__: 
  - Extended functionality which relies on __external libraries__ needs to be imported separately:
    - AudioTools/[AudioCodecs](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioCodecs)
    - AudioTools/[AudioLibs](https://github.com/pschatzmann/arduino-audio-tools/tree/main/src/AudioLibs)
- Just adding an #include "AudioTools.h" should not impact the program storage and global variables! 
- Separate between __basic API__ (e.g I2SStream) and __platform specific driver classes__:  Platform specific differences are handled in __AudioConfig.h__ where you can configure, activate or deactivate specific functionality.
- Try to be as platform independent as possible: 
  - If compiled outside of Arduino use our own Stream and Print implementation
  - __Avoid__ any other __Arduino__ or C++ __data structures__ that might not be available in all platforms (e.g. Arduino String, c++ string)
  - Use the AudioConfig.h to define global parameters and platform specific differences
- Support __cmake__ so that software can be built on the desktop and other platforms
- __Templated audio classe names__ that need the audio data type should end with T: e.g CsvStreamT<int16_t>. It is recommended to also provide the corresponding classes w/o type names which either default to int16_t or use the type defined in the audio info. E.g CsvStream is using the data type defined by the bits_per_sample.