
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

### The Video Player

In order to simplfy the playback of videos we can use the [VideoPlayer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html) class. It is the video counterpart of `AudioPlayer` — it wraps the whole demux → decode → sync → output pipeline behind one object driven by a single `copy()` call per `loop()`.

#### Pipeline

```
Stream (source) → copy() → MultiVideoDemuxer
                              ├─ video → PacedVideoOutput (buffer+pace) → MultiVideoDecoder → VideoOutput
                              └─ audio → [AudioTimeSourceStream, optional] → MultiDecoder → audio output
```

## Key building blocks (all members, all start empty)

- `default_demuxer` — a `MultiVideoDemuxer`, populated via `addDemuxer()`.
- `default_video_decoder` — a `MultiVideoDecoder`, populated via `addVideoDecoder()`.
- `default_audio_decoder` — a `MultiDecoder`, populated via `addAudioDecoder()`.
- `video_sync` — a `PacedVideoOutput` sitting between the demuxer's video output and the actual decoder, buffering/scheduling frames.
- `audio_clock` / `audio_out` — optional `AudioTimeSourceStream` + `EncodedAudioStream`, wired only if you call `setAudioOutput()`.

Nothing is pre-registered — this class pulls in zero container/codec libraries by itself. You register exactly what your content needs:

```cpp
DemuxerAVI aviDemuxer;
VideoPlayer player(aviDemuxer, tftOutput, audioOut);
player.addVideoDecoder(h264Decoder);
player.addVideoDecoder(mjpegDecoder);
player.addAudioDecoder(mp3Decoder, "audio/mpeg");
player.begin(file);
```

Then in `loop()`: `if (player.copy() == 0) { file.close(); ... }`.

#### Lifecycle

- **Constructors**: video-only, or video+audio (with `AudioOutput&`, `Print&`, or `AudioStream&` — picks the most specific overload so audio-info notifications reach the real output).
- **`begin(Stream&)`**: wires everything up — video decoder's output/output-source, `video_sync` as the demuxer's video sink, optionally the audio chain (audio clock unless `setUseAudioClock(false)`) — then calls `default_demuxer.begin()`.
- **`copy()`**: reads one buffer's worth (default 1024 bytes, `setBufferSize()`) from the source, keeps `video_sync`'s fps synced with the demuxer's parsed rate, writes it into the demuxer (retrying on partial accepts). Returns bytes copied, `0` when source is exhausted — same convention as `CodecCopy`.
- **`copyAll()`**: blocking loop calling `copy()` until it returns 0.
- **`end()`** tears the pipeline down (stops `video_sync`'s background render task, decoders, demuxer); **`setActive(false)`** just pauses `copy()`/`copyAll()` without tearing down.

#### Audio clock caveat

`setUseAudioClock()` defaults to `true` — as soon as an audio output is wired, video is paced against its actual playback progress instead of wall-clock time (the common case for content carrying both tracks). Call `setUseAudioClock(false)` to opt back out if the "audio" track never actually delivers bytes (silent/absent audio) — wiring the clock against a track like that stalls video forever waiting for a clock that never moves (this bit `decode-mp4.ino` historically, per the class comment). Video-only playback (no audio output wired) is always paced against wall-clock time regardless of this setting.

#### VideoPlayerFull ([VideoPlayerFull.h](src/AudioTools/Video/VideoPlayerFull.h))

A subclass that pre-registers every video codec (H264/MJPEG/MPEG-1) and the common audio ones (MP3/AAC/MP2) in its constructor — the "just point it at a file" convenience, at the cost of pulling in all those codec libraries unconditionally. Still requires you to pass a demuxer (or `MultiVideoDemuxerFull` for "any container format" too). WAV is deliberately excluded.

One gap worth noting: it doesn't cover the seek-backed/spooled MP4 strategies (`decode-mp4-file.ino`/`decode-mp4-spooled.ino`) — those drive their `DemuxerMP4` directly instead of through `copy()`.








