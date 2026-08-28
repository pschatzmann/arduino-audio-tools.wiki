This library supports the recording and playback of video which contains both video frames and audio. Different container formats are used to store video on audio together in the same file.

## Container Formats

The simplest and therefore __most recommended container format__ is __AVI__ (Audio Video Interleave). It is simple to both encode and decode and you can easily mix audio and video together. It supports both different audio and video encodings.

Sometimes you can also find the __MPG__ (MPEG digital video and audio). As it names states the video is encoded as MPEG-1 (ISO/IEC 11172 part 2) video and the audio as MPEG-1 Layer II ("MP2") audio but mp3 audio usually works also just fine.  

On the desktop you can also find __MP4__ (formally MPEG-4 Part 14). If you are careful and know what you are doing you can also use it on a Microcontroller. The core issue is that you need to read all the metadata first in order to be able to decode the video and audio and this requires a lot of RAM, or you use some direct access using Files or store the metadata temporarily in some files. 

## Audio Formats

Here is an overview of the most frequent audio formats by container format with the most frequently used variant in bold: 

Format | AVI | MPG | MP4 | Description
-------|-----|-----|-----|--------------------------------------------------
PCM    |  X  |  X  |     | uncompressed, high quality, large files
MP3    |__X__|     | (X) | very common, lossy compression
AAC    |  X  |  X  |__X__| efficient lossy compression
ADPCM  |  X  |     |     | older compressed audio format
MP2    |     |__X__|     | MPEG-1 Layer II audio
Opus   |     |     | (X) | Codec developed Internet Engineering Task Force (IETF)

## Video Encoding Formats

Video Codec | AVI | MPG | MP4 | Description
-- | -- | -- | -- | --
MPEG-1 |   | X |   | Older MPEG video standard
MPEG-2 |   | X |   | DVD/broadcast video
MPEG-4 Part 2 (DivX/Xvid) | X |   | X | Older MPEG-4 video
H.264 / AVC | (X) | (X) | X | Very common modern video codec
H.265 / HEVC |   | (X) | X | Efficient modern codec
AV1 |   |   | (X) | Newer, highly efficient codec

</body></html>



