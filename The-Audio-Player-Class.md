It is pretty simple to build a simple audio player with the help of the Stream API. E.g. a SD file is a subclass of an Arduino Stream, so all you need to do is to copy from the file stream to the desired output stream. Finally you need to add some logic which handles the end of file to automatically process the next file and maybe a status flag to halt and continue the processing. In addition it adds only a little bit of additional complexity to add volume control and meta data support.

In order to simplify things, I decided to provide this functionality as well and to prove the point: The initial version of the [AudioPlayer class](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_player.html) took only 120 lines of code to implement!

The AudioPlayer supports 

- __multiple audio data sources__ (AudioSourceURL, AudioSourceCallback, File based sources (see below))
- __different Output__ Scenarios (I2S, PWM, A2DP etc). Just pass the desired output stream object to the constructor.
- __different Decoders__ for MP3, AAC, WAV. Just pass the desired decoder object to the constructor.
- __Volume Control__ (by calling player.setVolume())
- __Stopping and Resuming__ the processing (by calling player.stop() and player.play())
- __Navigation__: You can move to the next file by calling player.next(), previous(), setIndex();
- __Metadata__
- __multiple processor architectures__

## AudioSource

An [AudioSource](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source.html) is the abstract API used by the AudioPlayer class to __navigate__ and access the audio stream. You can create your own source or just use one of the existing implementations.

## Arduino - File Based Audio Sources
There are quite a few options to choose from (when using an ESP32).
- [AudioSourceSD](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_s_d.html): Using the [Arduino SD library](https://www.arduino.cc/reference/en/libraries/sd/)
- [AudioSourceIdxSD](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_idx_s_d.html): SD Library with an index file
- [AudioSourceSDFAT](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_s_d_f_a_t.html): [SDFAT library](https://github.com/greiman/SdFat)
- [AudioSourceIdxSDFAT](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_idx_s_d_f_a_t.html): SDFAT library with index file
- [AudioSourceSDMMC](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_s_d_m_m_c.html#a9ec33b3846c90d4cfd9098535ae2ae31): ESP32 SDMMC library
- [AudioSourceIdxSDMMC](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_idx_s_d_m_m_c.html): SDMMC library with index file 
- [AudioSourceSPIFFS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_s_p_i_f_f_s.html): using the SPIFFS file system
- [AudioSourceLittleFS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_little_f_s.html): using the LittleFS file system

If you select an index file based implementation, the system creates an index file and navigates using the content of the file. You can delete or reorder the content at your will to build your individual playlist! 

For the other platforms (e.g. RP2040) I concentrated to have the SDFAT based implementation working. Please feel free to extend the support of the other implementations to other processors as well and help the project by submitting a pull request.

## Espressif IDF Virtual File System
In the IDF we can use the POSIX C file operations to access the files. The Virtual File System is making different file systems available under different directory names. I am providing the necessary wrapper classes to manage this functionality:

- [AudioSourceVFS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_v_f_s.html)

## Precondition for Using File Based Audio Sources

Before using this functionality, make sure that your SD or file implementation is working properly! You can find plenty of resources on the internet to learn how to create, open and read files...

## Other Sources

- [AudioSourceCallback](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_callback.html) Implement your own logic just by providing some simple callback methods
- [AudioSourceURL](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_u_r_l.html) Provide the Audio from the internet via different URLs
- [AudioSourceDynamicURL](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_dynamic_u_r_l.html) Same as above, but you can add new urls dynamically
- [AudioSourceFTP](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_f_t_p.html) Access the audio data from a FTP Server using the [TinyFTP](https://github.com/pschatzmann/TinyFTP) library. The matching file names of the directory are stored, so you can limit the number of files.
- [AudioSourceSMB](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_s_m_b.html) Access the audio data from a Windows, macOS, Samba or NAS share (SMB) using the [TinySMB](https://github.com/pschatzmann/TinySMB) library. The directory is scanned recursively and the file names are not stored: the share is listed each time a new file is selected, so the files are played in the order provided by the server.
- [AudioSourceVector<StreamType>](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_vector.html) A flexible DataSource that can dynamically store (file) paths
- [AudioSourceArray<StreamType>](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_source_vector.html) An efficient data source that can use an Array of file names preferrably stored in PROGMEM


## Examples

Here are a couple of examples that demonstrate how to use the AudioPlayer class:

- [A Simple SdFat Audio Player](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-player/player-sdfat-i2s)
- [A Simple SDMMC Audio Player](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-player/player-sdmmc-audiokit)
- [A Simple SD Audio Player](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-player/player-sd-audiokit)
- [A Simple SPIFFS Audio Player](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-player/player-spiffs-i2s/player-spiffs-i2s.ino)
- [A Simple LittleFS Audio Player](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-player/player-littlefs-i2s/player-littlefs-i2s.ino)
- [A Simple FTP Audio Player](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-player/player-ftp-audiokit/player-ftp-audiokit.ino)
- [A Simple SMB Audio Player](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-player/player-smb-audiokit/player-smb-audiokit.ino)
- [A Simple Network Streaming Audio Player](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/http-client/player-url-i2s)
- [A Simple Callback Audio Player](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-player/player-callback-i2s)
- [A Simple SdFat Audio Player with Output to Bluetooth Speaker](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-communication/a2dp/player-sdfat-a2dp)
- [An AudioSourceVector example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/tests/player/test-vector-source/test-vector-source.ino)
- [An AudioSourceArray example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/tests/player/test-array-source/test-array-source.ino)
- [VFS test](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/tests/player/test-vfs/test-vfs.ino)

# Further Reading
- [Playing Multiple Files in Sequence](https://github.com/pschatzmann/arduino-audio-tools/wiki/Playing-Multiple-Files-in-Sequence)
- [Remote Control](https://www.pschatzmann.ch/home/2025/04/19/remote-control-for-the-arduino-audiotools-audioplayer/)


