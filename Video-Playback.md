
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

