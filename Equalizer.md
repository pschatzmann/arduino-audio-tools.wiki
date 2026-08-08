I am providing a simple 3 band equalizer, inspired by the classic [musicdsp.org 3-band EQ](https://www.musicdsp.org/en/latest/Filters/236-3-band-equaliser.html), which splits the audio spectrum into a __low__, __medium__ and __high__ band and lets you boost or cut each band independently with a gain multiplier:

- [Equalizer3Bands](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_equalizer3_bands_t.html) -- the same frequency and gain settings apply to all channels.
- [Equalizer3BandsPerChannel](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_equalizer3_bands_per_channel_t.html) -- each channel can have its own frequencies and gains.

Both are `Stream`/`Print` wrappers: you write (or read) PCM data through them like any other `AudioStream`, and the equalization is applied in place.

## Configuration

Both classes share the same [ConfigEqualizer3Bands](https://pschatzmann.github.io/arduino-audio-tools/structaudio__tools_1_1_config_equalizer3_bands.html) configuration object, which extends `AudioInfo` (`channels`, `bits_per_sample`, `sample_rate`) with:

| Field | Default | Meaning |
|-------|---------|---------|
| `freq_low` | 880 | Cutoff in Hz between the low band and the medium band |
| `freq_high` | 5000 | Cutoff in Hz between the medium band and the high band |
| `gain_low` | 1.0 | Gain multiplier for the low band (DC to `freq_low`) |
| `gain_medium` | 1.0 | Gain multiplier for the medium band (`freq_low` to `freq_high`) |
| `gain_high` | 1.0 | Gain multiplier for the high band (`freq_high` to Nyquist) |

Gains are plain multipliers, not dB: `0.0` = silence, `1.0` = unity (no change), `2.0` = 6dB boost. 16, 24 and 32 bit PCM are supported.

The configuration object is passed to `begin()` __by reference__, so you must not use a stack-local temporary that goes out of scope -- keep it around (e.g. as a global or member variable) for as long as the equalizer is in use.

Once `begin()` has run, you can update `gain_low`/`gain_medium`/`gain_high` on the configuration object directly at any time (e.g. from `loop()`) without calling any other method. If you change `freq_low`/`freq_high` you need to call `begin()` again to recompute the filter coefficients.

## Basic Example

Here is the [full example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/a2dp/basic-a2dp-eq-audiokit/basic-a2dp-eq-audiokit.ino), which equalizes Bluetooth A2DP audio before playing it out on an AudioKit. You just need to wrap the final output and send the output to the equalizer:

```C++
#include "AudioTools.h"
#include "AudioTools/Communication/A2DPStream.h" // install https://github.com/pschatzmann/ESP32-A2DP
#include "AudioTools/AudioLibs/AudioBoardStream.h" // install https://github.com/pschatzmann/arduino-audio-driver

BluetoothA2DPSink a2dp_sink;
AudioBoardStream kit(AudioKitEs8388V1); 
Equalizer3Bands eq(kit);
ConfigEqualizer3Bands cfg_eq;

// Write data to AudioKit in callback
void read_data_stream(const uint8_t *data, uint32_t length) {
    eq.write(data, length);
}

void setup() {
  Serial.begin(115200);
  AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Info);

  // setup output
  auto cfg = kit.defaultConfig(TX_MODE);
  cfg.sd_active = false;
  kit.begin(cfg);
  kit.setVolume(1.0);

  // setup equalizer
  cfg_eq = eq.defaultConfig();
  cfg_eq.setAudioInfo(cfg); // use channels, bits_per_sample and sample_rate from kit
  cfg_eq.gain_low = 0.5; 
  cfg_eq.gain_medium = 0.5;
  cfg_eq.gain_high = 1.0;
  eq.begin(cfg_eq);

  // register callback
  a2dp_sink.set_stream_reader(read_data_stream, false);
  a2dp_sink.start("AudioKit");
}

void loop() {
}
```

`cfg_eq.setAudioInfo(cfg)` copies `channels`/`bits_per_sample`/`sample_rate` from another `AudioInfo` (here, the AudioKit's output config), so you don't have to set them one by one.

If you'd rather filter on the way in, you can wrap the __source__ instead of the output -- both `write()` and `readBytes()` apply the equalizer, so you can put `eq` on whichever side of a `StreamCopy` is more convenient.

## Per-Channel Equalizer

Use [Equalizer3BandsPerChannel](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_equalizer3_bands_per_channel_t.html) when different channels need different frequencies or gains -- e.g. compensating for a channel-specific speaker response, or giving each channel of a multi-mic input its own tuning.

```C++
Equalizer3BandsPerChannel eq(out);

void setup() {
  auto cfg = eq.defaultConfig();
  cfg.channels = 2;
  cfg.sample_rate = 44100;
  eq.begin(cfg);

  // channel 0: boost the low end
  eq.setChannelFrequencies(0, 880, 5000);
  eq.setChannelGains(0, 1.5, 1.0, 1.0);

  // channel 1: cut the low end, boost the highs
  eq.setChannelFrequencies(1, 880, 5000);
  eq.setChannelGains(1, 0.5, 1.0, 1.5);
}
```

`setChannelFrequencies()` recomputes that channel's filter coefficients immediately -- no need to call `begin()` again. `getChannelFrequencies()`/`getChannelGains()` let you read the current per-channel settings back.

## Fixed-Point and Software-Float Support (FPU-less Microcontrollers)

Both classes are templated on the arithmetic type used internally for the filter state and coefficients: [Equalizer3BandsT\<T\>](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_equalizer3_bands_t.html) and [Equalizer3BandsPerChannelT\<T\>](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_equalizer3_bands_per_channel_t.html). `Equalizer3Bands`/`Equalizer3BandsPerChannel` (used above, no template argument) are just aliases for `T=float`, kept for backwards compatibility -- all existing sketches keep working unchanged.

On a microcontroller without an FPU (e.g. the RP2040), native `float` math is emulated in software and can be very slow. Instantiate the template directly with [q1_14_t](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1q1__14__t.html) or [soft_float_t](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1soft__float__t.html) instead to do all the per-sample math with integer instructions only -- see the [Filters](Filters#fixed-point-and-software-float-filter-types) page for details on both types:

```C++
#include "AudioTools/CoreAudio/AudioBasic/soft_float_t.h"

Equalizer3BandsT<q1_14_t> eq(out);       // fixed-point Q1.14
// or
Equalizer3BandsT<soft_float_t> eq(out);  // software mantissa+exponent float
```

Everything else (`ConfigEqualizer3Bands`, `begin()`, dynamic gain updates, `setChannelFrequencies`/`setChannelGains` on the per-channel variant) works identically regardless of `T`. `q1_14_t`/`soft_float_t` output tracks the `float` version within a fraction of a percent -- the difference is purely which instructions the MCU executes, not the resulting sound.

# See Also

- [Filters](Filters) -- the underlying BiQuad filter family, and more on `q1_14_t`/`soft_float_t`.
