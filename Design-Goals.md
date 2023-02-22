This project is guided by the following goals:

- __Header only__ implementation (so that there is no need for any compiled static or dynamic library)
- Use base concept of Arduino __Streams__ to read and write Audio Data
- Separate between __basic API__ (e.g I2SStream) and __platform specific driver classes__
- __Avoid__ any other __Arduino__ or C++ __data structures__ that might not be available in all platforms (e.g. String, string)
- If compiled outside of Arduino use our own Stream and Print implementation
- Support __cmake__ so that software can be built on the desktop
- Try to be as platform independent as possible
