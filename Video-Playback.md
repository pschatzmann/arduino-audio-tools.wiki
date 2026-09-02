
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

### Audio/Video Synchronization

A container's demuxer just hands bytes to whatever consumes them, as fast as it can parse them — a `Demuxer::write()` call has no idea what time it "should" be. Left alone, the video decoder would render every frame back-to-back, as fast as decode+display allows, with no relationship to how fast the audio is actually being played. [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) is the piece that fixes that: it sits between the demuxer's video output and the real decoder, buffers a small window of frames, and releases each one only once its own scheduled presentation time has arrived — timed against a clock.

#### The clock: wall-clock vs. audio-derived

`PacedVideoOutput::setAudioClock()` takes anything implementing `TimeSource` (a single `playbackTime()` method returning elapsed ms). Two flavors are used in practice:

- **Wall-clock** (the default when no clock is set): `millis()`. Simple, but drifts against playback — a codec that occasionally decodes slower than real time for one frame doesn't "lose" that time against the wall clock, so playback creeps ahead of the audio over a long file.
- **[`AudioTimeSourceStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_time_source_stream.html)** — a thin `AudioStream` wrapper you insert between the audio decoder and the real audio output (`EncodedAudioStream → AudioTimeSourceStream → AudioBoardStream/I2SStream`). Every `write()`/`readBytes()` call passing PCM bytes through it adds `bytes → ms` (derived from the stream's own `sample_rate`/`channels`/`bits_per_sample`) to a running total, returned by `playbackTime()`. This is *not* wall-clock time extrapolated forward — it's a pure sum of audio actually handed downstream, so it stalls exactly when the audio pipeline stalls (e.g. the caller is busy elsewhere in a shared demux loop) instead of drifting ahead of it. Pacing video against this instead of `millis()` is what keeps the two tracks in sync over an entire file, not just at the start.

`VideoPlayer` wires this automatically: `setUseAudioClock()` defaults to `true`, so as soon as you give it an audio output it inserts its own `AudioTimeSourceStream` between the audio decoder and your output and calls `video_sync.setAudioClock()` for you — see the [VideoPlayer section](#the-video-player) above. Wiring it by hand (the pattern every `sd-*-video.ino` example used before `VideoPlayer` existed) looks like:

```cpp
AudioTimeSourceStream audioClock(out);      // out = your real audio output
EncodedAudioStream audioOut(&audioClock, &audioDecoder);
PacedVideoOutput videoSync(videoDecoder);
videoSync.setAudioClock(audioClock);
```

**Caveat**: only wire a real, continuously-delivering audio track this way. A clock fed from a track that never actually produces bytes (silent/absent audio, or a demuxer that never calls into it) never advances — and video paced against a clock that never moves waits forever. This is exactly why `VideoPlayer` still lets you call `setUseAudioClock(false)` to fall back to wall-clock pacing when you know the content has no usable audio track.

#### Per-frame scheduling

Each frame handed to `PacedVideoOutput::write()` is tagged with a target presentation time: `frame_index / fps` (`fps` from `setFps()`, kept in sync with the demuxer's own parsed rate — `VideoPlayer::copy()` does this every call). The background render task waits until `clock.playbackTime() >= target time` before actually decoding+displaying that frame, so the *rate* frames render at follows the video's own encoded fps, anchored to wherever the clock currently is.

`setSchedulingDelayMs()` adds a fixed correction on top of that target time. It exists because an `AudioTimeSourceStream` clock advances the moment PCM bytes are *accepted* by `write()` — not when they become audible. A typical `AudioBoardStream`/I2S output buffers `buffer_size * buffer_count` bytes internally before they actually reach the speaker, so without this correction every frame would render measurably *before* its matching audio is actually heard. Set it to roughly the output's own configured buffering latency (e.g. ~115 ms for a ~20 KB I2S buffer) to cancel that out — see each `sd-*-video.ino` example's own `setSchedulingDelayMs()` call for a worked value.

#### Falling behind: dropping vs. resyncing

Decode+render can't always keep up with the recording frame rate on a given board — a slow I-frame, a momentarily busy SD card, etc. `PacedVideoOutput` has two independent, escalating responses:

1. **Dropping** (`setCatchUpThresholdFrames()`, default 1.0 frame period): once the most recently rendered frame was already this many frame-periods late, `write()` starts silently discarding non-keyframes *before* they're even queued, instead of letting the backlog grow further. Keyframes are never dropped this way (losing one would desync every dependent P-frame that follows it). `setIgnorePFrames()` goes further — it unconditionally drops every non-keyframe, regardless of lateness, for content where P-frame decode is simply too slow to ever be worth it (see `sd-mpg-video.ino`).
2. **Resyncing**: dropping alone can only slow a backlog's growth, never shrink it — the producer can't deliver frames faster than real time either. Three independent triggers (`setResyncThresholdMs()`, `setResyncQueueFillFraction()`, `setMaxQueuedIFrames()`) each catch a *sustained* backlog from a different angle (how late the current frame is; how full the frame queue is; how many undrained keyframes are backed up). Once any fires, the render task gives up on the entire backlog, keeps only the freshest keyframe still in it, and jumps its schedule anchor forward to render that — a visible jump in playback, but one that recovers instead of lagging indefinitely. Any P-frame arriving right after a resync is discarded until a real keyframe resets the decoder's reference-frame state.

#### Diagnostics

`PacedVideoOutput::logTo(Print&)` (and its `VideoPlayer::logTo(Print&)` forwarder) prints a one-line-per-call summary — input/output fps, average render time (split I- vs. P-frame, plus a decode-vs-render split for decoders like `H264Decoder` that track it separately), frame/drop counts, and queue fill level — everything needed to tell "decode is too slow" apart from "the source can't keep up" apart from "this is all fine". Every `sd-*-video.ino` example calls it once a second from `loop()`.








