

## Compressed Audio 

Unfortunately the available memory on Microcontrollers is quite restricted and we do not get very far by __storing__ a (uncompressed) WAV file e.g. in program/flesh memory, so I started to look into __compressed audio formats__: The compression and decompression can be done with the help of __Codecs__. Codecs are also important if you need to __transmit audio__ data at a high sampling rate over a line with limited capacity.

On the desktop we can use the [FFmpeg project](https://www.ffmpeg.org/) which comes with a rich set of functionality. Unfortunately the situation is much more fragmented for Microcontrollers.

I started to collect the relevant libraries and in order to make things simple to use I also added __a simple C++ API__ on top of the available libraries:
- [AudioDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_decoder.html) convert an encoded format to 16 bit PCM
- [AudioEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_encoder.html) convert from 16 bit PCM data to the encoded format.

## Supported Codecs

Library  | Class           | Include                     | Function     | Format | Application |
---------|-----------------|-----------------------------|--------------|--------|-------------|
-| [DecoderL8](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_decoder_l8.html) | AudioCodecs/CodecL8.h | Decoding | PCM | Audio
-| [EncoderL8](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoder_l8.html) | AudioCodecs/CodecL8.h   |  Encoding| PCM | Audio
-| [DecoderL16](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_decoder_l16.html) | AudioCodecs/CodecL16.h | Decoding | PCM | Audio
-| [EncoderL16](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoder_l16.html) | AudioCodecs/CodecL16.h   |  Encoding| PCM | Audio
-| [DecoderFloat](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_decoder_float.html) | AudioCodecs/CodecFloat.h | Decoding | PCM | Audio
-| [EncoderFloat](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoder_float.html) | AudioCodecs/CodecFloat.h   |  Encoding| PCM | Audio
-| [WAVDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_w_a_v_decoder.html) | AudioCodecs/CodecWAV.h | Decoding | WAV | Audio
-| [WAVEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_w_a_v_encoder.html) | AudioCodecs/CodecWAV.h   |  Encoding| WAV | Audio
-| [WavIMADecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_wav_i_m_a_decoder.html) | AudioCodecs/CodecWavIMA.h | Decoding | WAV/IMA | Audio   
-| [DSFDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_d_s_f_decoder.html) | AudioCodecs/CodecDSF.h | Decoding | DSD/DSF | Audio
-| [DSFEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_d_s_f_encoder.html) | AudioCodecs/CodecDSF.h   |  Encoding| DSD/DSF | Audio
-| [DecoderBase64](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_decoder_base64.html) | AudioCodecs/CodecBase64.h | Decoding | Base64 | 
-| [EncoderBase64](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoder_base64.html) | AudioCodecs/CodecBase64.h   |  Encoding| Base64 | 
-| [ADTSDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_d_t_s_decoder.html) | AudioCodecs/CodecADTS.h   |  Decoding| ADTS | Audio
-| [MetaDataFilterDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_meta_data_filter_decoder.html) |    |  Decoding | MP3 | Audio
[libhelix](https://github.com/pschatzmann/codec-helix) | [MP3DecoderHelix](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p3_decoder_helix.html) | AudioCodecs/CodecMP3Helix.h | Decoding | MP3 | Audio
[libmad](https://github.com/pschatzmann/codec-mad)   | [MP3DecoderMAD](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p3_decoder_m_a_d.html)   | AudioCodecs/CodecMP3MAD.h   | Decoding | MP3 | Audio
[minimp3](https://github.com/pschatzmann/codec-minimp3)   | [MP3DecoderMini](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p3_decoder_mini.html)  | AudioCodecs/CodecMP3Mini.h   | Decoding | MP3 | Audio
[liblame](https://github.com/pschatzmann/codec-lame)   | [MP3EncoderLAME](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p3_encoder_l_a_m_e.html)   | AudioCodecs/CodecMP3LAME.h   | Encoding | MP3 | Audio
[codec-shine](https://github.com/pschatzmann/codec-shine)   | [MP3EncoderShine](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p3_encoder_shine.html)   | AudioCodecs/CodecMP3Shine.h   | Encoding | MP3 | Audio
[TinyMP2](https://github.com/pschatzmann/TinyMP2)   | [MP2Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p2_decoder.html)   | AudioCodecs/CodecMP2.h   | Decoding | MP2 | Audio
[libhelix](https://github.com/pschatzmann/codec-helix) | [AACDecoderHelix](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_decoder_helix.html) | AudioCodecs/CodecAACHelix.h | Decoding | AAC | Audio
[libfaad](https://github.com/pschatzmann/codec-faad)  | [AACDecoderFAAD](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_decoder_f_a_a_d.html)   | AudioCodecs/CodecAACFAAD.h   |  Decoding | AAC | Audio
[codec-faad2](https://github.com/pschatzmann/codec-faad2)  | [AACDecoderFAAD2](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_decoder_f_a_a_d2.html)   | AudioCodecs/CodecAACFAAD2.h   |  Decoding | AAC | Audio
[codec-faac](https://github.com/pschatzmann/codec-faac)  | [AACEncoderFAAC](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_encoder_f_a_a_c.html)   | AudioCodecs/CodecAACFAAC.h   |  Encoding | AAC | Audio
[fdk-aac](https://github.com/pschatzmann/codec-fdk-aac)  | [AACDecoderFDK](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_decoder_f_d_k.html)   | AudioCodecs/CodecAACFDK.h   |  Decoding | AAC | Audio
[fdk-aac](https://github.com/pschatzmann/codec-fdk-aac)  | [AACEncoderFDK](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_encoder_f_d_k.html)   | AudioCodecs/CodecAACFDK.h   |  Encoding | AAC | Audio
[vo-aacenc](https://github.com/pschatzmann/codec-vo-aacenc)  | [AACEncoderVO](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_a_c_encoder_v_o.html)   | AudioCodecs/CodecAACVO.h   |  Encoding | AAC | Audio
[libflac](https://github.com/pschatzmann/codec-flac) | [FLACDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_f_l_a_c_decoder.html) | AudioCodecs/CodecFLAC.h | Decoding | FLAC | Audio 
[libflac](https://github.com/pschatzmann/codec-flac) | [FLACEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_f_l_a_c_encoder.html) | AudioCodecs/CodecFLAC.h | Encoding | FLAC | Audio  
[libfoxenflac](https://github.com/pschatzmann/codec-libfoxenflac) | [FLACDecoderFoxen](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_f_l_a_c_decoder_foxen.html) | AudioCodecs/CodecFLACFoxen.h | Decoding | FLAC | Audio  
[libvorbis-tremor](https://github.com/pschatzmann/codec-vorbis-tremor) | [VorbisDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_vorbis_decoder.html) | AudioCodecs/CodecVorbis.h | Decoding | OGG Vorbis | Audio
[libsbc](https://github.com/pschatzmann/codec-sbc) | [SBCDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_s_b_c_decoder.html) | AudioCodecs/CodecSBC.h | Decoding | SBC | Audio 
[libsbc](https://github.com/pschatzmann/codec-sbc) | [SBCEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_s_b_c_encoder.html) | AudioCodecs/CodecSBC.h | Encoding | SBC | Audio 
[liblc3](https://github.com/pschatzmann/codec-lc3) | [LC3Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_l_c3_decoder.html) | AudioCodecs/CodecLC3.h | Decoding | LC3 | Audio 
[liblc3](https://github.com/pschatzmann/codec-lc3) | [LC3Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_l_c3_encoder.html) | AudioCodecs/CodecLC3.h | Encoding | LC3 | Audio 
[libopenaptx](https://github.com/pschatzmann/codec-openaptx) | [APTXDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_p_t_x_decoder.html) | AudioCodecs/CodecAPTX.h | Decoding | APTX | Audio 
[libopenaptx](https://github.com/pschatzmann/codec-openaptx) | [APTXEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_p_t_x_encoder.html) | AudioCodecs/CodecAPTX.h | Encoding | APTX | Audio 
[codec-opus](https://github.com/pschatzmann/codec-opus) | [OpusAudioDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_opus_audio_decoder.html) | AudioCodecs/CodecOpus.h | Decoding | Opus | Audio  
[codec-opus](https://github.com/pschatzmann/codec-opus) | [OpusAudioEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_opus_audio_encoder.html) | AudioCodecs/CodecOpus.h | Encoding | Opus | Audio 
[codec-opus](https://github.com/pschatzmann/codec-opus) | [OpusOggDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_opus_ogg_decoder.html) | AudioCodecs/CodecOpusOgg.h | Decoding | Opus | Audio  
[codec-opus](https://github.com/pschatzmann/codec-opus) | [OpusOggEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_opus_ogg_encoder.html) | AudioCodecs/CodecOpusOgg.h | Encoding | Opus | Audio 
[adpcm](https://github.com/pschatzmann/adpcm) | [ADPCMDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_d_p_c_m_decoder.html) | AudioCodecs/CodecADPCM.h | Decoding | ADPCM | Audio 
[adpcm](https://github.com/pschatzmann/adpcm) | [ADPCMEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_d_p_c_m_encoder.html) | AudioCodecs/CodecADPCM.h | Encoding | ADPCM | Audio 
[adpcm-xq](https://github.com/pschatzmann/codec-adpcm-xq) | [ADPCMDecoderXQ](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_d_p_c_m_decoder_x_q.html) | AudioCodecs/CodecADPCM.h | Decoding | ADPCM | Audio 
[adpcm-xq](https://github.com/pschatzmann/codec-adpcm-xq) | [ADPCMEncoderXQ](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_d_p_c_m_encoder_x_q.html) | AudioCodecs/CodecADPCM.h | Encoding | ADPCM | Audio 
[alac](https://github.com/pschatzmann/codec-alac) | [EncoderALAC](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoder_a_l_a_c.html) | AudioCodecs/CodecALAC.h | Encoding | ALAC | Audio 
[alac](https://github.com/pschatzmann/codec-alac) | [DecoderALAC](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_decoder_a_l_a_c.html) | AudioCodecs/CodecALAC.h | Encoding | ALAC | Audio 
[codec-ac3](https://github.com/pschatzmann/codec-ac3) | [AC3AudioDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_c3_audio_decoder.html) | AudioCodecs/CodecAC3.h | Decoding | AC-3 (Dolby Digital) | Audio 
[libgsm](https://github.com/pschatzmann/codec-gsm) | [GSMDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g_s_m_decoder.html) | AudioCodecs/CodecGSM.h | Decoding | GSM | Speech 
[libgsm](https://github.com/pschatzmann/codec-gsm) | [GSMEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g_s_m_encoder.html) | AudioCodecs/CodecGSM.h | Encoding | GSM | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G711_ALAWDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g711___a_l_a_w_decoder.html) | AudioCodecs/CodecG7xx.h | Decoding | ALAW | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G711_ALAWEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g711___a_l_a_w_encoder.html) | AudioCodecs/CodecG7xx.h | Encoding | ALAW| Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G711_ULAWDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g711___u_l_a_w_decoder.html) | AudioCodecs/CodecG7xx.h | Decoding | ULAW| Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G711_ULAWEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g711___u_l_a_w_encoder.html) | AudioCodecs/CodecG7xx.h | Encoding | ULAW | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G721Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g721_decoder.html) | AudioCodecs/CodecG7xx.h | Decoding | G.721 | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G721Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g711_encoder.html) | AudioCodecs/CodecG7xx.h | Encoding | G.721 | Speech 
[libg722](https://github.com/pschatzmann/codec-g722) | [G722Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g722_decoder.html) | AudioCodecs/CodecG722.h | Decoding | G.722 | Speech 
[libg722](https://github.com/pschatzmann/codec-g722) | [G722Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g722_encoder.html) | AudioCodecs/CodecG722.h | Encoding | G.722 | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G723_24Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g723__24_decoder.html) | AudioCodecs/CodecG7xx.h | Decoding | G.723 | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G723_24Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g723__24_encoder.html) | AudioCodecs/CodecG7xx.h | Encoding | G.723 | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G723_40Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g723__40_decoder.html) | AudioCodecs/CodecG7xx.h | Decoding | G.723 | Speech 
[libg7xx](https://github.com/pschatzmann/codec-g7xx) | [G723_40Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g723__40_encoder.html) | AudioCodecs/CodecG7xx.h | Encoding | G.723 | Speech 
[codec-bcg729](https://github.com/pschatzmann/codec-bcg729) | [G729Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g729_decoder.html) | AudioCodecs/CodecG729.h | Decoding | G.729 | Speech 
[codec-bcg729](https://github.com/pschatzmann/codec-bcg729) | [G729Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_g729_encoder.html) | AudioCodecs/CodecG729.h | Encoding | G.729 | Speech 
[codec2](https://github.com/pschatzmann/codec-codec2) | [Codec2Decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_codec2_decoder.html) | AudioCodecs/CodecCodec2.h | Decoding | Codec2 | Speech 
[codec2](https://github.com/pschatzmann/codec-codec2) | [Codec2Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_codec2_encoder.html) | AudioCodecs/CodecCodec2.h | Encoding | Codec2 | Speech 
[codec-amr](https://github.com/pschatzmann/codec-amr) | [AMRNBEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_m_r_n_b_encoder.html) | AudioCodecs/CodecAMRNB.h | Encoding | AMR narowband | Speech 
[codec-amr](https://github.com/pschatzmann/codec-amr) | [AMRNBDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_m_r_n_b_decoder.html) | AudioCodecs/CodecAMRNB.h | Decoding | AMR narrowband | Speech 
[codec-amr](https://github.com/pschatzmann/codec-amr) | [AMRWBEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_m_r_w_b_encoder.html) | AudioCodecs/CodecAMRWB.h | Encoding | AMR wideband | Speech 
[codec-amr](https://github.com/pschatzmann/codec-amr) | [AMRWBDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_m_r_w_b_decoder.html) | AudioCodecs/CodecAMRWB.h | Decoding | AMR wideband | Speech 


## Container
An audio container, also known as a container format, is a file format that encapsulates audio data, along with metadata and other information. There are quite a few codecs that must be used with a container because the auidio format does not specify how the individual encoded segements can be recovered.

Library  | Class           | Include                     | Function     | Format | Application |
---------|-----------------|-----------------------------|--------------|--------|-------------|
[codec-ogg](https://github.com/pschatzmann/codec-ogg) | [OggContainerDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_ogg_container_decoder.html) | AudioCodecs/ContainerOgg.h | Decoding | Ogg | Audio  
[codec-ogg](https://github.com/pschatzmann/codec-ogg) | [OggContainerEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_ogg_container_encoder.html) | AudioCodecs/ContainerOgg.h | Encoding | Ogg | Audio 
-| [BinaryContainerEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_binary_container_encoder.html) | AudioCodecs/ContainerBinary.h | Encoding | - | Audio |
-| [BinaryContainerDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_binary_container_decoder.html) | AudioCodecs/ContainerBinary.h | Decoding | - | Audio |
-| [OSCContainerEncoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_o_s_c_container_encoder.html) | AudioCodecs/ContainerOSC.h | Encoding | - | Audio |
-| [OSCContainerDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_o_s_c_container_decoder.html) | AudioCodecs/ContainerOSC.h | Decoding | - | Audio |
-| [AVIDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_a_v_i_decoder.html) | AudioCodecs/ContainerAVI.h |  Decoding| AVI | Video
-| [MTSDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_t_s_decoder.html) | AudioCodecs/CodecMTS.h   |  Decoding| MPEG-TS (MTS)| Audio
[tsdemux](https://github.com/pschatzmann/codec-tsdemux)| [MTSDecoderDemux](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_t_s_decoder_t_s_demux.html) | AudioCodecs/CodecTSDemux.h | Decoding | video/mp2t MPEG-TS MTS | Audio Video
## Installation

If you want to use a codec, do not forget that you need to __install the related library__!

Please note that [codec-faad](https://github.com/pschatzmann/codec-faad) and [codec-faad2](https://github.com/pschatzmann/codec-faad2) can be installed in parallel, but you can __use only one of them in the same sketch__: so either include AudioCodecs/CodecAACFAAD.h or AudioCodecs/CodecAACFAAD2.h.

## Decoding 

Most decoders inherit from [AudioDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_decoder.html). I am also providing an integration into my [Arduino Audio Tools](https://github.com/pschatzmann/arduino-audio-tools) where you can use these libraries with the [EncodedAudioStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoded_audio_stream.html) class:

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"
#include "BabyElephantWalk60_mp3.h"

MemoryStream data(BabyElephantWalk60_mp3, BabyElephantWalk60_mp3_len); // MP3 data source
I2SStream i2s; // final output of decoded stream
MP3DecoderHelix mp3; // Codec
EncodedAudioStream dec(&i2s, &mp3); // Decoding stream
StreamCopy copier(dec, data); // copy in to out

void setup(){
  Serial.begin(115200);

  i2s.begin();
  dec.begin();
}

void loop(){
  if (mp3) {
    copier.copy();
  } 
}

```
The above stream is implementing the following flow: _mp3 MemoryStream -copy-> EncodedAudioStream -> I2SStream_
This method is used by __most codecs__.

## The MultiDecoder

I have added the [MultiDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_decoder.html) class to support the decoding of multiple data formats. The actual decoder is only opened at it's first use: The relevant decoder is determined dynamically at the first write from the __determined mime type__. You can add your own custom mime type determination logic.

When you change the data source to provide a new format you need to call end() on the EncodedAudioStream, to let the decoder know that it needs to determine a new format.


```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"
#include "AudioTools/AudioCodecs/CodecAACHelix.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/Communication/AudioHttp.h"

URLStream url("ssid","password");
I2SStream i2s;
MultiDecoder multi;
MP3DecoderHelix mp3;
AACDecoderHelix aac;
WAVDecoder wav;
EncodedAudioStream dec(&i2s, &multi); // Decoding stream
StreamCopy copier(dec, url); // copy url to decoder


void setup(){
  Serial.begin(115200);
  AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Info);  

  // register supported codecs with their mime type
  multi.addDecoder(mp3, "audio/mpeg");
  multi.addDecoder(aac, "audio/aac");
  multi.addDecoder(wav, "audio/vnd.wave");

  // setup i2s
  auto config = i2s.defaultConfig(TX_MODE);
  // you could define e.g your pins and change other settings
  //config.pin_ws = 10;
  //config.pin_bck = 11;
  //config.pin_data = 12;
  //config.mode = I2S_STD_FORMAT;
  i2s.begin(config);

  // setup I2S based on sampling rate provided by decoder
  dec.begin();

// mp3 radio
  url.begin("http://stream.srg-ssr.ch/m/rsj/mp3_128","audio/mpeg");

}

void loop(){
  copier.copy();
}
```
Please note:
- The distinction between mp3 and aac just from their content is difficult and can't be 100% reliable. Files are more reliable because mp3 usually starts with some metadata.
- You can provide the URLStream object in the constructor of the MultiDecoder, so that the system can look up the mime type from the http response.
- The [MimeDetector](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_mime_detector.html) contains different alternatives predefined implementations that you can use when you [add a decoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_decoder.html#a559f519d8332873c347fa30b7d81b78f).
- If you don't want to rely on the automatic determination you can select the decoder by calling the [selectDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_decoder.html#a43e932d48021b3527f68b4e1c70024cd) method.
- You can use the predefined [DecoderHelix](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_decoder_helix.html) class to achieve the same as described in the example above.


## Decoding on the Input Side

You can also decode on the input side, which is less efficient, but sometimes more convenient.
This is implementing the following flow: _mp3 MemoryStream -> EncodedAudioStream  -copy->  I2SStream_

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"
#include "BabyElephantWalk60_mp3.h"

MemoryStream data(BabyElephantWalk60_mp3, BabyElephantWalk60_mp3_len); // MP3 data source
MP3DecoderHelix mp3;
EncodedAudioStream dec(&data, &mp3); // Decoding stream
I2SStream i2s; // final output of decoded stream
StreamCopy copier(i2s, dec); // copy dec to out

void setup(){
  Serial.begin(115200);

  i2s.begin();
  dec.addNotifyAudioChange(i2s);
//dec.resizeReadResultQueue(1024 * 10);
  dec.begin();
}

void loop(){
  copier.copy();
}

```
- Please note that the read functionality is implemented by reading the data from the indicated source and calling the write functionality on the decoder to store the result in a queue. Calling readBytes() is then providing the data from this queue.
- The MP3 decoder provides the PCM data in big arrays (e.g. 4608 bytes). The default decoding queue might not be big enough to store this result, so you might need to specify the queue size yourself. You can do this by setting it to a fixed size by calling dec.resizeReadResultQueue(1024 * 10);
.

Because of this complexity I do not recommend this functionality for beginners and only use it if you have a good understanding of the result sizes provided by the involved functionality.

## Streaming Decoding

__Ogg (FLACDecoder) and Vorbis VorbisDecoder__ are using an alternative method which is pulling the data directly from an input stream:

In this case a [StreamingDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_streaming_decoder.html) is used.

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecVorbis.h"

const char* ssid = "ssid";
const char* pwd = "password";
URLStream url(ssid, pwd);
VorbisDecoder dec;
I2SStream i2s;

void setup() {
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  i2s.begin(i2s.defaultConfig(TX_MODE));

  url.begin("http://marmalade.scenesat.com:8086/bitjam.ogg","application/ogg");

  // setup decoder
  dec.setInputStream(url);
  dec.setOutputStream(i2s);
  dec.begin();
}

void loop() {
  dec.copy();
}

```
You can transform any AudioDecoder into a StreamingDecoder with the help of a [StreamingDecoderAdapter](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_streaming_decoder_adapter.html).

## MultiStreamingDecoder

The [MultiStreamingDecoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_streaming_decoder.html) class is able to handle multiple decoders: It supports both [StreamingDecoders](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_streaming_decoder.html) and regular [AudioDecoders](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_decoder.html) efficiently. 
The mime type is determined internally with the help of the MimeDetector class. Alternatively you can specify the mime source: This is helpfull if you want to determine the mime e.g. from an URLStream.

```C++
#include "AudioTools.h"
#include "AudioTools/AudioCodecs/CodecMP3Helix.h"
#include "AudioTools/AudioCodecs/CodecAACHelix.h"
#include "AudioTools/AudioCodecs/CodecVorbis.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"

URLStream url("Phil Schatzmann","sabrina01"); 
AudioBoardStream i2s(AudioKitEs8388V1); // final output of decoded stream
MP3DecoderHelix mp3;
AACDecoderHelix aac;
VorbisDecoder ogg;
MultiStreamingDecoder multi;

void setup(){
  Serial.begin(115200);
  AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Info);  

  // setup i2s
  auto config = i2s.defaultConfig(TX_MODE);
  i2s.begin(config);

  // register supported codecs with their mime type
  multi.addDecoder(mp3, "audio/mpeg");
  multi.addDecoder(aac, "audio/aac");
  multi.addDecoder(ogg, "audio/ogg; codec=vorbis"); // from mime detector
  multi.addDecoder(ogg, "application/ogg"); // from url

  // setup I2S based on sampling rate provided by decoder
  multi.setInput(url);
  multi.setOutput(i2s);
  multi.setMimeSource(url); // get mime from url
  multi.begin();

  // select a urls
  //url.begin("http://stream.srg-ssr.ch/m/rsj/mp3_128");
  //url.begin("https://audio.wavefarm.org/pondstation.mp3");
  url.begin("https://locus.creacast.com:9443/santander_bay.ogg");

}

void loop(){
  multi.copy();
}

```


## Encoding

The encoding of audio data to a different format is also done with the help of the [EncodedAudioStream class](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoded_audio_stream.html). The only difference (to the decoding examples) is that we pass an [Encoder](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_encoder.html) as argument. 

Here is the related Arduino sketch:
```C++
#include "AudioTools.h"
#include "SdFat.h"

AudioInfo info(44100, 2, 16);                                          // The stream will have 2 channels 
WhiteNoiseGenerator<int16_t> noise(32000);                             // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> in_stream(noise);                   // Stream generated from sine wave
SdFat SD;
File audioFile;                                                   // final output stream
WAVEncoder encoder;
EncodedAudioStream out_stream(&audioFile, &encoder);             // encode as wav file
StreamCopy copier(out_stream, in_stream);                                // copies sound to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  

  auto cfg = noise.defaultConfig();
  cfg.copyFrom(info);
  noise.begin(info);

  in_stream.begin();

  // we need to provide the audio information to the encoder
  
  out_stream.begin(info);
  // open the output file
  SD.begin(SdSpiConfig(PIN_CS, DEDICATED_SPI, SD_SCK_MHZ(2)));
  audioFile = SD.open("/test/002.wav", O_WRITE | O_CREAT);
}

void loop(){
    copier.copy();  
    // audioFile.flush(); // force write down of data
}
```
We create an input stream which is based on some sound generator. In the out_stream we indicate the final output stream (which is a file in the example) and the encoder that is used when the data is written: _GeneratedSoundStream -copy-> EncodedAudioStream -> File_

Please note the following:

- you need to make sure that the file content is written to the file by calling __audioFile.close()__ at the end - or by flushing the individual writes.
- call __out_stream.begin()__ before you write to a __new file__, this makes sure that the header is written to the file if necessary (e.g. for WAV files).
- Before you start to write to a file, __delete the file__ or move to the beginning. Otherwise the content is just appended!
- This example is using the sdfat library, but you can use __any other Arduino file library__ implementation.
- __MP3 and AAC__ are quire popular audio format, but they require a lot of memory and are at the edge what a Microcontroller can do. I recommend to avoid them and to __prefer a lean format__ like ADPCM.

## Further Information

- [Codecs and Containers](https://www.pschatzmann.ch/home/2023/04/28/arduino-audio-tools-codecs-and-containers/)
- [Codec related blogs](https://www.pschatzmann.ch/home/tag/codecs/)