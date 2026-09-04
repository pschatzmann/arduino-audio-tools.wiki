This library supports the recording and playback of video which contains both video frames and audio. Different __container formats__ are used to store __video on audio together__ in the same file.

## Container Formats

The simplest and therefore __most recommended container format__ is __AVI__ (Audio Video Interleave). It is simple to both encode and decode and you can easily mix audio and video together. It supports both different audio and video encodings.

Sometimes you can also find the __MPG__ (MPEG digital video and audio). As it names states the video is encoded as MPEG-1 (ISO/IEC 11172 part 2) video and the audio as MPEG-1 Layer II ("MP2") audio but mp3 audio usually works also just fine.  

On the desktop you can also find __MP4__ (formally MPEG-4 Part 14). If you are careful and know what you are doing you can also use it on a Microcontroller. The core issue is that you need to read all the metadata first in order to be able to decode the video and audio and this requires a lot of RAM, or you use some direct access using Files or store the metadata temporarily in some files. 

## Audio Encoding Formats

Here is an overview of the most frequent audio formats by container format with the most frequently used variant in bold: 

Format | AVI | MPG | MP4 | Description
-------|-----|-----|-----|--------------------------------------------------
PCM    |  X  |  X  |     | uncompressed, high quality, large files
MP3    |__X__|     | (X) | very common, lossy compression
AAC    |  X  |  X  |__X__| efficient lossy compression
ADPCM  |  X  |     |     | older compressed audio format
MP2    |     |__X__|     | MPEG-1 Layer II audio
Opus   |     |     | (X) | Codec developed Internet Engineering Task Force (IETF)
AC-3   |  X  |     | (X) | Dolby Digital, common on DVD/broadcast rips - needs [codec-ac3](https://github.com/pschatzmann/codec-ac3) (AC3AudioDecoder)

PCM files are uncompressed and not only use a lot of space, but also require a lot of bandwidth, so they should be avoided on microcontrollers: However if you prefer to use it anyhow, I suggest to go for 8 bit mono only.

## Video Encoding Formats

Here is the corresponding overview for the supported video encoding formats what we can use on Microcontrollers:

Video Codec | AVI | MPG | MP4| Description
--          | --  | --  | -- | --
MJPEG       |__X__|     |__X__| Motion JEPG (Most efficient format on Microcontrollers
MPEG-2      |     |__X__|    | DVD/broadcast video
H.264       | (X) | (X) | X  | Very common modern video codec















  






