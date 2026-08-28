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

PCM files are uncompressed and not only use a lot of space, but also require a lot of bandwidth, so they should be avoided on microcontrollers: However if you prefer to use it anyhow, I suggest to go for 8 bit mono only.

## Video Encoding Formats

Here is the corresponding overview for the supported video encoding formats what we can use on Microcontrollers:

Video Codec | AVI | MPG | MP4| Description
--          | --  | --  | -- | --
MJPEG       |__X__|     |__X__| Motion JEPG (Most efficient format on Microcontrollers
MPEG-2      |     |__X__|    | DVD/broadcast video
H.264       | (X) | (X) | X  | Very common modern video codec

## Playing a Video

The function to extract audio and video from a container is called __demuxing__.The audio needs to be fed into an audio decoder and the video into a video decoder.

### Demuxers

Here are the supported Demuxers:

- [DemuxerAVI](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_a_v_i.html)
- [DemuxerMPG](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p_g.html)
- [DemuxerMP4](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html)
- [MultiVideoDemuxer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer.html) add Demuxers above
- [MultiVideoDemuxerFull](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer_full.html) AVI, MPG and MP4 support 

### Audio Decoders

Details can be found in the generic [Audio Codec documentation](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio). I recommend to  use a [MultiDecoder](https://github.com/pschatzmann/arduino-audio-tools/wiki/Encoding-and-Decoding-of-Audio#the-multidecoder) so that you can support multiple formats.

### Video Decoders

The Video Decoders provided by this library have a [common API](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_decoder.html). In order to use the class below, you need to install the corresponsing codec library.

Format | Class           | Library
-------|-----------------|----------------
MJPEG  | [MJPEGDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_j_p_e_g_decoder.html) | [TinyJPEG](https://github.com/pschatzmann/TinyJPEG)
MPEG-2 | [MPGDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p_g_decoder.html) | [TinyMPGDecoder](https://github.com/pschatzmann/TinyMPG)     
H.264  | [H264Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html) | [TinyH264](https://github.com/pschatzmann/TinyH264)
H.264  | [H264DecoderESP32S3](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder_e_s_p32_s3.html) | [codec-h264-ESP32S3](https://github.com/pschatzmann/codec-h264-ESP32S3)
| - | [MultiVideoDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_decoder.html) | add one ore multiple decoders
| - | [MultiVideoDecoderFull](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_decoder_full.html) | MJPEG, MPEG-3 and H.264 support













  






