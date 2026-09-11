
The function to extract audio and video from a container is called **demuxing**. The audio needs to be fed into an audio decoder and the video into a video decoder.

**Contents**

- [Demuxers](#demuxers)
- [Audio Decoders](#audio-decoders)
- [Video Decoders](#video-decoders)
- [Realistic Resolution & Frame Rate](#realistic-resolution--frame-rate)
- [MP4 Decoding: Known Challenges & Solutions](#mp4-decoding-known-challenges--solutions)
- [The Video Player](#the-video-player)
- [Audio/Video Synchronization](#audiovideo-synchronization)

### Demuxers

Here are the supported Demuxers:

- [DemuxerAVI](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_a_v_i.html)
- [DemuxerMPG](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p_g.html)
- [DemuxerMP4](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html)
- [DemuxerMTS](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_t_s.html) - MPEG Transport Stream (`.ts`); discovers its video/audio track PIDs and codecs from the stream's own PAT/PMT rather than assuming a fixed layout, so it works against any standards-conformant file, not just one produced by [`MuxerMTS`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_muxer_m_t_s.html)
- [MultiVideoDemuxer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer.html) add Demuxers above
- [MultiVideoDemuxerFull](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer_full.html) AVI, MPG, MP4 and MTS support 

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

### Realistic Resolution & Frame Rate

The video files these decoders were written against are QCIF-ish (176×144) at a handful of frames/second - **not** the original source resolution/fps of whatever you're transcoding from. A microcontroller-class board (ESP32-S3, no GPU) cannot software-decode a 720p/24fps H.264 stream in real time, and even hardware-accelerated decode ([`H264DecoderESP32S3`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder_e_s_p32_s3.html)) is built around small frames. Feeding a decoder full-resolution/full-fps source content doesn't fail outright - it just falls permanently behind, and [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) spends the whole file dropping frames and resyncing (see [Falling behind](#falling-behind-dropping-vs-resyncing) below) instead of ever catching up.

**Recommendation**: downscale to **176×144** and reduce the frame rate to something your specific board+decoder can actually sustain - measure it, don't guess (see [Measuring your own board](#measuring-your-own-board) below). All the ffmpeg recipes in this chapter start from that baseline; adjust `scale=`/`fps=` for your own panel/content, but keep expectations proportional - doubling either dimension roughly triples decode+render cost.

#### PSRAM: essential, not optional

Every video example/board in this chapter has PSRAM, and that's not incidental - even at the modest 176×144 baseline above, video decoding needs far more RAM than a typical microcontroller's internal SRAM has to spare (ESP32(-S3) internal SRAM is a few hundred KB shared with WiFi/BT stacks, TLS, and everything else already running - not the multi-hundred-KB-to-multi-MB video needs below):

- **Decoded picture buffers**: [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html)/[`MPGDecoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p_g_decoder.html) allocate their reference/output picture buffers via `H264_DEFAULT_ALLOCATOR`/`MPG_DEFAULT_ALLOCATOR`, which both default to PSRAM on ESP32 (falling back to internal heap only if PSRAM is absent/exhausted - see either macro's own comment in `CodecH264.h`/`CodecMPG.h`). A single 176×144 RGB565 frame is ~51 KB; both codecs need several of these held as reference pictures at once, not just one. [`MJPEGDecoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_j_p_e_g_decoder.html)'s own frame buffers (`Vector<uint8_t>`, no PSRAM allocator) stay on internal heap regardless - one reason it needs less PSRAM than the other two, alongside not needing multiple reference pictures at all (every frame is independently decodable).
- **[`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html)'s frame queue**: `setQueueBytes()` sizes it (every `sd-*-video.ino` example uses 40 KB+; H.264 content with larger frames may need more); `setQueueUsePSRAM()` defaults to `true` (PSRAM-backed) for exactly this reason - a queue sized in the hundreds of KB against internal heap alone can fail to allocate at all, or starve everything else (WiFi, the audio stack) that also needs internal heap. Call `setQueueUsePSRAM(false)` only if you have a specific reason to prefer internal heap for it instead.
- **Scaling/format-conversion scratch buffers** (`OutputTinyGPU::setScaleToFit()`, I420→RGB565 conversion, ...) add further allocations on top of the above, sized to the *panel's* resolution, not just the source video's.

None of these individually *require* PSRAM - the allocators fall back to internal heap "silently" - but on a real board doing anything else at the same time (WiFi, audio decode, the LCD driver's own buffers), that fallback is a fragile way to run out of memory mid-playback rather than a real alternative. **Use a board with PSRAM** for video decoding - both `setQueueUsePSRAM()` and `H264_DEFAULT_ALLOCATOR`'s picture-buffer allocator already default to it, so there's normally nothing to opt into; just make sure the board actually has PSRAM (and it's enabled in your build) so those defaults have something to fall back onto.

#### Measuring your own board

[`sd-measure-fps.ino`](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-videos/measure-fps/sd-measure-fps) benchmarks real, achievable decode(+display) throughput for a file on your own board: no audio decode, no [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) pacing - just demux → decode → display, back to back, as fast as [`CodecCopy`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_codec_copy.html) can feed bytes in. It auto-detects container (AVI/MP4/MPG/MTS) and codec (H264/MJPEG/MPEG-1) via [`MultiVideoDemuxerFull`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer_full.html)/[`MultiVideoDecoderFull`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_decoder_full.html), and reports (via [`OutputFPSMeter`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_output_f_p_s_meter.html), also usable standalone) the fps actually achieved plus an I-/P-frame breakdown - exactly the ceiling [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) itself needs to stay under. Run this against your own file/board *before* picking an fps for your ffmpeg encode and a `setSchedulingDelayMs()`/`setQueueBytes()`/... tuning for actual playback.

**Video-only, not the full picture**: every number in this chapter (and `sd-measure-fps.ino` itself) comes from a video-only run - no audio track decoded at all. Real playback (any `sd-*-video.ino` example, or [`VideoPlayer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html) with an audio output wired) shares the same CPU between video decode/display *and* audio decode (AAC/MP3/MP2/...) plus the I2S/audio-driver write - so the achievable video fps with audio playing alongside it is measurably lower than these video-only figures, sometimes considerably so depending on the audio codec's own decode cost. Pick your encode fps with headroom below the video-only ceiling measured here, not right up against it - or re-run a benchmark that also drives your actual audio chain if you need a precise number.

**Real example** (H264, real playback with audio via [`VideoPlayer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html), `PacedVideoOutput::logTo()` output): `avg render ms - overall: 57.4` implies a decode+render ceiling of `1000/57.4 ≈ 17.4 fps` if nothing else were competing for the CPU - but the actual `output fps` measured was only **11.5**, a further ~34% short of even that ceiling. [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html)'s own per-call timer only measures the render call itself, not time its background task spends waiting to be scheduled at all - so this gap is invisible in `avg render ms`, only in the `input fps`/`output fps` divergence and the resulting drop/resync warnings. The audio decode + I2S write task (same CPU core, unless separated) is the most likely cause: pin video decode to its own core via `setTaskParameters(..., core)` (see [Multicore](#multicore-audio-and-video-decoding-on-separate-cores) below) before reaching for a lower encode fps if you see this pattern (`output fps` well below `1000/avg render ms`) in your own logs.

For comparison, the same board/method with **MJPEG** instead of H264 (same audio track playing alongside it): `avg render ms - overall: 49.2` implies a ceiling of `1000/49.2 ≈ 20.3 fps`, and the actual `output fps` measured was **19.7** - only ~3% short of the ceiling, vs. H264's ~34% shortfall above. MJPEG's render task loses far less ground to audio contention here, likely simply because its own render call is shorter (~49 ms vs. H264's ~57 ms), leaving proportionally more idle time for the scheduler to service it promptly even while sharing a core with audio decode. Frames still back up and resync periodically in this log (`input fps` 26.2 still outruns even MJPEG's 19.7 output, `dropped I` climbing) - the underlying "your encode fps needs headroom" advice above still applies, this is only about *how much* headroom audio contention costs you for a given codec.

#### H264Decoder ([TinyH264](https://github.com/pschatzmann/TinyH264))

This decoder is implemented by the [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html) class.

```
ffmpeg -i in.mkv -vf "scale=176:144,fps=7" -pix_fmt yuv420p -c:v libx264 \
  -profile:v baseline -level 3.0 -g 15 -crf 28 output176x144.avi
```

Baseline profile is required (TinyH264 is a baseline-only decoder - no B-frames, no CABAC); `-g 15` keeps GOPs short so a dropped/resynced backlog recovers quickly (see [Falling behind](#falling-behind-dropping-vs-resyncing) below).

If baseline decode is still too slow for your board, a more constrained encode trades visual quality for a much cheaper per-frame decode - no B-frames, no CABAC, no 8×8 transform, simplified motion estimation, a short GOP, and a low bitrate cap:

```
ffmpeg -i in.mkv -vf "scale=176:144,fps=8" -pix_fmt yuv420p -c:v libx264 \
  -profile:v baseline -level 2.0 -preset veryfast -tune zerolatency \
  -x264-params "bframes=0:ref=1:weightp=0:cabac=0:8x8dct=0:me=dia:subme=0" \
  -g 7 -keyint_min 7 -sc_threshold 0 \
  -b:v 200k -maxrate 250k -bufsize 250k output176x144-lowpower.avi
```

**Measured** ([`sd-measure-fps.ino`](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-videos/measure-fps/sd-measure-fps), Hosyond ESP32-S3 2.8" Display - ILI9341 SPI panel, `setScaleToFit(true)`, decode+display combined, steady-state after warm-up):

Container | Frames | Avg fps | Avg ms - I | Avg ms - P | Avg ms - overall
----------|--------|---------|------------|------------|------------------
AVI (baseline recipe above) | 1638 (234 I / 1404 P) | 16.4 | 82.9 | 56.1 | 59.9
MP4 (faststart, see [MP4 Decoding](#mp4-decoding-known-challenges--solutions) below) | 264 (11 I / 253 P) | 15.7 | 76.2 | 62.1 | 62.6

I-frames cost noticeably more than P-frames on this board (baseline profile still means a full intra decode per I-frame vs. motion-compensated P-frames) - a short GOP means paying that cost more often, so there's a real tradeoff between GOP length (recovery speed after a resync) and average throughput.

#### H264DecoderESP32S3 ([codec-h264-ESP32S3](https://github.com/pschatzmann/codec-h264-ESP32S3))

This decoder is implemented by the [`H264DecoderESP32S3`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder_e_s_p32_s3.html) class.

Same encode recipe as [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html) above (it decodes the same baseline Annex-B stream) - just swap the include (`AudioTools/Video/CodecH264ESP32S3.h`) and the decoder instance for the hardware/`esp_h264`-backed one on ESP32-S3 boards, no other pipeline change needed. Not yet benchmarked here - run `sd-measure-fps.ino` against your own board/file (swap [`MultiVideoDecoderFull`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_decoder_full.html)'s registration, or wire it directly) to get real numbers; expect it to clear [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html)'s software numbers by a wide margin since decode moves off the CPU entirely, but display/SPI push (see [Audio/Video Synchronization](#audiovideo-synchronization) below - it's still on the CPU) becomes proportionally more of the total cost.

#### MJPEGDecoder ([TinyJPEG](https://github.com/pschatzmann/TinyJPEG))

This decoder is implemented by the [`MJPEGDecoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_j_p_e_g_decoder.html) class.

```
ffmpeg -i in.mkv -vf "scale=176:144,fps=7" -c:v mjpeg output176x144-mjpeg.avi
```

Every MJPEG frame is a complete, independently decodable image (no inter-frame prediction, no GOP to speak of) - simpler to decode per frame than H.264, but with no motion compensation to exploit, the same visual quality typically costs more bits/frame, so this trades CPU for bandwidth/storage compared to H264Decoder.

**Measured** (same board/method as [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html) above):

Container | Frames | Avg fps | Avg ms - I | Avg ms - overall
----------|--------|---------|------------|------------------
AVI (recipe above) | 351 (350 I / 1 P) | 22.9 | 42.9 | 42.9

Almost every frame here is classified "I" (`MJPEGDecoder::isKeyFrame()` always returns true - see its own comment: MJPEG is effectively "all I-frames"), so the P column isn't meaningful on its own; the I/overall figures are what to compare against H264Decoder/MPGDecoder above. Noticeably faster per-frame than either at this resolution on this board, at the bandwidth/storage cost noted above.

#### MPGDecoder ([TinyMPG](https://github.com/pschatzmann/TinyMPG), MPEG-1)

This decoder is implemented by the [`MPGDecoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_m_p_g_decoder.html) class.

```
ffmpeg -i in.mkv -vf "scale=176:144,fps=8" -c:v mpeg1video -g 15 -bf 0 \
  -q:v 5 -c:a mp2 -b:a 128k output176x144.mpg
```

`-bf 0` disables B-pictures - **not optional in practice**: TinyMPG only decodes I/P (see `MPGDecoder::isMpeg1KeyFrame()`'s own comment), so a stream that still contains B-pictures doesn't just cost a few held-back `hadOutput()==false` calls (see [`VideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_output.html)`::hadOutput()`'s own comment) - real playback with a B-frame-containing file has been reported as choppy with actual decode errors, not just the ordinary catch-up/resync warnings. `-g 15` keeps the GOP short for the same fast-recovery-after-a-resync reason as [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html)'s recipe above.

**fps needs real headroom, more than the other two codecs here**: an earlier version of this recipe used `fps=24` (matching the source's own frame rate) - on the same board as the measured table below, that produced only ~9-11 fps actual output against `avg render ms - P` around 75-78 ms (implying a ceiling of only `1000/77 ≈ 13 fps` even before audio contention, and the audio chapter above), a constant stream of "falling behind"/"dropping P frames" warnings, and visibly choppy playback. `fps=8` in the recipe above leaves real margin under that ceiling instead of running right up against it - see [Measuring your own board](#measuring-your-own-board) up top rather than assuming MPGDecoder is as fast as [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html)'s numbers below might suggest.

**Measured** (same board/method as [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html) above, this `fps=8`/`-g 15`/`-bf 0` recipe, video-only per the caveat above):

Container | Frames | Avg fps | Avg ms - I | Avg ms - P | Avg ms - overall
----------|--------|---------|------------|------------|------------------
MPG | 436 (36 I / 400 P) | 16.6 | 49.9 | 57.9 | 57.2

Interestingly P-frames cost *more* than I-frames here (unlike H264Decoder above) - TinyMPG's P-frame motion compensation overhead apparently outweighs the I-frame's larger intra-only payload on this board/content. This is also why MPGDecoder needs more fps headroom than the table alone suggests: a video-only 16.6 fps average, with real playback (audio decode competing, per the caveat above) pushing P-frame cost up further still.

### MP4 Decoding: Known Challenges & Solutions

[`DemuxerMP4`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html) is a forward-only streaming demuxer (no seek needed against the incoming byte stream itself), which comes with some MP4-specific constraints beyond the resolution/fps guidance above:

- **Requires "faststart" muxing** (`moov` before `mdat`). Without it, [`DemuxerMP4`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html) can't resolve the audio/video interleave without seeking, which it deliberately doesn't do against the live stream. Fix: `ffmpeg ... -movflags +faststart`, or remux an existing file with `ffmpeg -i in.mp4 -c copy -movflags +faststart out.mp4`.
  - **Known ffmpeg pitfall**: applying `-movflags +faststart` in the *same* pass as encoding can, on some ffmpeg builds, produce a file with a duplicated `moov` atom and mismatched sample offsets (confirmed via `ffmpeg -v warning -i out.mp4 -f null -`: `"Found duplicated MOOV Atom. Skipped it"`, followed by garbled NAL sizes). Encode plain first, then faststart-remux as a **separate** copy pass:
    ```
    ffmpeg -i in.mkv -vf scale=176:144 -pix_fmt yuv420p -c:v libx264 \
      -profile:v baseline -level 3.0 -g 25 -c:a aac output-plain.mp4
    ffmpeg -i output-plain.mp4 -c copy -movflags +faststart output176x144.mp4
    ```
- **Video scope**: one H.264/`avc1` track only - HEVC is detected and skipped with a warning. No pixel decoder is bundled for anything else; [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html)/[`H264DecoderESP32S3`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder_e_s_p32_s3.html) are your only video decode options for MP4 content in this library.
- **RAM-backed sample tables by default**: [`DemuxerMP4`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html) parses `stsz`/`stsc`/`stco`/`stts` into RAM as `moov` is parsed - a feature-length movie's tables can cost several MB, more than many boards have to spare. Two alternatives trade that RAM for something else instead of needing it all at once:
  - [`SourceSeekSampleTableStore`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_source_seek_sample_table_store.html) (see `decode-mp4-file.ino`) - keeps only the first table entry's file offset, seeks back into the original file to re-read entries on demand during `mdat` playback. No scratch storage needed, but the source must support `seek()` and stay open for the whole playback (won't work over a live, non-seekable HTTP stream).
  - [`SpoolFileSampleTableStore`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_spool_file_sample_table_store.html) (see `decode-mp4-spooled.ino`) - writes its own private scratch copy of each table to small spool files as `moov` streams past, then reads them back on demand. Works even against a non-seekable source (e.g. live HTTP), at the cost of real spool-file disk I/O and up to 8 scratch files (4 tables × up to 2 tracks).
  - [`VideoPlayerFull`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player_full.html) doesn't cover either alternative - it always uses the RAM-backed default; drive [`DemuxerMP4`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html) directly (as both examples above do) if you need one of these instead.
- **No `stts`/timing support**: `DemuxerMP4::write()` dispatches samples as soon as they're complete, with no built-in pacing of its own - exactly why [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) (see [Audio/Video Synchronization](#audiovideo-synchronization) below) exists as a separate stage rather than being redundant for MP4 specifically.

### The Video Player

In order to simplify the playback of videos we can use the [VideoPlayer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html) class. It is the video counterpart of [`AudioPlayer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_player.html) — it wraps the whole demux → decode → sync → output pipeline behind one object driven by a single `copy()` call per `loop()`.

#### Pipeline

```
Stream (source) → copy() → MultiVideoDemuxer
                              ├─ video → PacedVideoOutput (buffer+pace) → MultiVideoDecoder → VideoOutput
                              └─ audio → [AudioTimeSourceStream, optional] → MultiDecoder → audio output
```

## Key building blocks (all members, all start empty)

- `default_demuxer` — a [`MultiVideoDemuxer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer.html), populated via `addDemuxer()`.
- `default_video_decoder` — a [`MultiVideoDecoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_decoder.html), populated via `addVideoDecoder()`.
- `default_audio_decoder` — a [`MultiDecoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_decoder.html), populated via `addAudioDecoder()`.
- `video_sync` — a [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) sitting between the demuxer's video output and the actual decoder, buffering/scheduling frames.
- `audio_clock` / `audio_out` — optional [`AudioTimeSourceStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_time_source_stream.html) + [`EncodedAudioStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoded_audio_stream.html), wired only if an audio outut has been defined.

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
- **`copy()`**: reads one buffer's worth (default 1024 bytes, `setBufferSize()`) from the source, keeps `video_sync`'s fps synced with the demuxer's parsed rate, writes it into the demuxer (retrying on partial accepts). Returns bytes copied, `0` when source is exhausted — same convention as [`CodecCopy`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_codec_copy.html).
- **`copyAll()`**: blocking loop calling `copy()` until it returns 0.
- **`end()`** tears the pipeline down (stops `video_sync`'s background render task, decoders, demuxer); **`setActive(false)`** just pauses `copy()`/`copyAll()` without tearing down.

#### Multicore: audio and video decoding on separate cores

`copy()` (source read → demux → audio decode) always runs on whichever core calls `loop()`/`copy()` — on Arduino-ESP32 that's core 1 by default. Video decode + paced render already run on their own background FreeRTOS task inside [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html), so no extra queue or task needs to be built to split the work — just pin that existing task to the other core:

```cpp
player.setTaskParameters(4096 /* stack words */, 5 /* priority */, 0 /* core */);
```

Call this before `begin()`. With `core = 0`, video decoding/rendering runs on core 0 while audio decode stays on core 1 (wherever `loop()` runs) — audio and video decode are then already running on separate cores with no further changes. `core = -1` (the default) leaves task placement to the scheduler.

#### Audio clock caveat

`setUseAudioClock()` defaults to `true` — as soon as an audio output is wired, video is paced against its actual playback progress instead of wall-clock time (the common case for content carrying both tracks). Call `setUseAudioClock(false)` to opt back out if the "audio" track never actually delivers bytes (silent/absent audio) — wiring the clock against a track like that stalls video forever waiting for a clock that never moves (this bit `decode-mp4.ino` historically, per the class comment). Video-only playback (no audio output wired) is always paced against wall-clock time regardless of this setting.

#### [VideoPlayerFull](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player_full.html)

A subclass that pre-registers every video codec (H264/MJPEG/MPEG-1) and the common audio ones (MP3/AAC/MP2) in its constructor — the "just point it at a file" convenience, at the cost of pulling in all those codec libraries unconditionally. Still requires you to pass a demuxer (or [`MultiVideoDemuxerFull`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_video_demuxer_full.html) for "any container format" too). WAV is deliberately excluded.

One gap worth noting: it doesn't cover the seek-backed/spooled MP4 strategies (`decode-mp4-file.ino`/`decode-mp4-spooled.ino`) — those drive their [`DemuxerMP4`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_demuxer_m_p4.html) directly instead of through `copy()`.

### Audio/Video Synchronization

A container's demuxer just hands bytes to whatever consumes them, as fast as it can parse them — a `Demuxer::write()` call has no idea what time it "should" be. Left alone, the video decoder would render every frame back-to-back, as fast as decode+display allows, with no relationship to how fast the audio is actually being played. [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) is the piece that fixes that: it sits between the demuxer's video output and the real decoder, buffers a small window of frames, and releases each one only once its own scheduled presentation time has arrived — timed against a clock.

#### The clock: wall-clock vs. audio-derived

`PacedVideoOutput::setAudioClock()` takes anything implementing [`TimeSource`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_time_source.html) (a single `playbackTime()` method returning elapsed ms). Two flavors are used in practice:

- **Wall-clock** (the default when no clock is set): `millis()`. Simple, but drifts against playback — a codec that occasionally decodes slower than real time for one frame doesn't "lose" that time against the wall clock, so playback creeps ahead of the audio over a long file.
- **[`AudioTimeSourceStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_time_source_stream.html)** — a thin [`AudioStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_stream.html) wrapper you insert between the audio decoder and the real audio output ([`EncodedAudioStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_encoded_audio_stream.html) → [`AudioTimeSourceStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_time_source_stream.html) → [`AudioBoardStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_board_stream.html)/[`I2SStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_stream.html)). Every `write()`/`readBytes()` call passing PCM bytes through it adds `bytes → ms` (derived from the stream's own `sample_rate`/`channels`/`bits_per_sample`) to a running total, returned by `playbackTime()`. This is *not* wall-clock time extrapolated forward — it's a pure sum of audio actually handed downstream, so it stalls exactly when the audio pipeline stalls (e.g. the caller is busy elsewhere in a shared demux loop) instead of drifting ahead of it. Pacing video against this instead of `millis()` is what keeps the two tracks in sync over an entire file, not just at the start.

[`VideoPlayer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html) wires this automatically: `setUseAudioClock()` defaults to `true`, so as soon as you give it an audio output it inserts its own [`AudioTimeSourceStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_time_source_stream.html) between the audio decoder and your output and calls `video_sync.setAudioClock()` for you — see the [VideoPlayer section](#the-video-player) above. Wiring it by hand (the pattern every `sd-*-video.ino` example used before [`VideoPlayer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html) existed) looks like:

```cpp
AudioTimeSourceStream audioClock(out);      // out = your real audio output
EncodedAudioStream audioOut(&audioClock, &audioDecoder);
PacedVideoOutput videoSync(videoDecoder);
videoSync.setAudioClock(audioClock);
```

**Caveat**: only wire a real, continuously-delivering audio track this way. A clock fed from a track that never actually produces bytes (silent/absent audio, or a demuxer that never calls into it) never advances — and video paced against a clock that never moves waits forever. This is exactly why [`VideoPlayer`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_video_player.html) still lets you call `setUseAudioClock(false)` to fall back to wall-clock pacing when you know the content has no usable audio track.

#### Per-frame scheduling

Each frame handed to `PacedVideoOutput::write()` is tagged with a target presentation time: `frame_index / fps` (`fps` from `setFps()`, kept in sync with the demuxer's own parsed rate — `VideoPlayer::copy()` does this every call). The background render task waits until `clock.playbackTime() >= target time` before actually decoding+displaying that frame, so the *rate* frames render at follows the video's own encoded fps, anchored to wherever the clock currently is.

`setSchedulingDelayMs()` adds a fixed correction on top of that target time. It exists because an [`AudioTimeSourceStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_time_source_stream.html) clock advances the moment PCM bytes are *accepted* by `write()` — not when they become audible. A typical [`AudioBoardStream`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_board_stream.html)/I2S output buffers `buffer_size * buffer_count` bytes internally before they actually reach the speaker, so without this correction every frame would render measurably *before* its matching audio is actually heard. Set it to roughly the output's own configured buffering latency (e.g. ~115 ms for a ~20 KB I2S buffer) to cancel that out — see each `sd-*-video.ino` example's own `setSchedulingDelayMs()` call for a worked value.

#### Falling behind: dropping vs. resyncing

Decode+render can't always keep up with the recording frame rate on a given board — a slow I-frame, a momentarily busy SD card, etc. [`PacedVideoOutput`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_paced_video_output.html) has two independent, escalating responses:

1. **Dropping**: once the most recently rendered frame was already too far behind schedule, `write()` starts silently discarding non-keyframes *before* they're even queued, instead of letting the backlog grow further. Keyframes are never dropped this way (losing one would desync every dependent P-frame that follows it).

   Method | Description
   -------|------------
   `setCatchUpThresholdFrames()` | How many frame-periods late the most recently rendered frame must be (default 1.0) before `write()` starts dropping non-keyframes ahead of the queue.
   `setIgnorePFrames()` | Goes further than the threshold above — unconditionally drops every non-keyframe, regardless of lateness, for content where P-frame decode is simply too slow to ever be worth it (see `sd-mpg-video.ino`).

2. **Resyncing**: dropping alone can only slow a backlog's growth, never shrink it — the producer can't deliver frames faster than real time either. Three independent triggers each catch a *sustained* backlog from a different angle (how late the current frame is; how full the frame queue is; how many undrained keyframes are backed up). Once any fires, the render task gives up on the entire backlog, keeps only the freshest keyframe still in it, and jumps its schedule anchor forward to render that — a visible jump in playback, but one that recovers instead of lagging indefinitely. Any P-frame arriving right after a resync is discarded until a real keyframe resets the decoder's reference-frame state.

   Method | Description
   -------|------------
   `setResyncThresholdMs()` | Triggers a resync once the current frame is this many milliseconds behind its scheduled presentation time.
   `setResyncQueueFillFraction()` | Triggers a resync once the frame queue has backed up to this fraction of its capacity.
   `setMaxQueuedIFrames()` | Triggers a resync once this many undrained keyframes have piled up in the queue.

#### Diagnostics

`PacedVideoOutput::logTo(Print&)` (and its `VideoPlayer::logTo(Print&)` forwarder) prints a one-line-per-call summary — input/output fps, average render time (split I- vs. P-frame, plus a decode-vs-render split for decoders like [`H264Decoder`](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_h264_decoder.html) that track it separately), frame/drop counts, and queue fill level — everything needed to tell "decode is too slow" apart from "the source can't keep up" apart from "this is all fine". Every `sd-*-video.ino` example calls it once a second from `loop()`.








