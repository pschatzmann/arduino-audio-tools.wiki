I am supporting the following Filter implementations:
- IIR Filter
- FIR Filter
- Bi-Quad Filter (first and second order, Direct Form I and II)
- Ready-made Low-Pass, High-Pass, Band-Pass, Notch, Low-Shelf and High-Shelf Filters
- Median Filter
- Second Order Sections (SOS) Filter
- No-Op Filter (pass-through placeholder)
- A Chain of Filters
- Any Custom Filter Implementation

Here is the [link to the documentation](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_filter.html) 

You will usually use these filter classes together with the [FilteredStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_filtered_stream.html) class. The use of this class is quite flexible since the filter is applied when you __read__ and when you __write__ the data: So you can wrap either the __copy source or the copy target__ stream in this class to achieve the same result.

## Filter Example

Here is an example using the [AudioKit](https://github.com/pschatzmann/arduino-audiokit) which supports both I2S input and output on the same channel. We are reading the audio data from AUDIO_HAL_ADC_INPUT_LINE2, apply a FIR filter on each of the 2 channels and write the output to the built in amplifier:


```C++
#include "AudioTools.h"
 
uint16_t sample_rate=44100;
uint16_t channels = 2;
I2SStream i2s;

// copy filtered values
FilteredStream<int16_t, float> inFiltered(i2s, channels);  // Defiles the filter as BaseConverter
StreamCopy copier(i2s, inFiltered);  // copies filtered audio to output

// define FIR filter
float coef[] = { 0.0209967345, 0.0960112308, 0.1460005493, 0.0960112308, 0.0209967345};

// Arduino Setup
void setup(void) {  
  // Open Serial 
  Serial.begin(115200);
  // change to Warning to improve the quality
  AudioLogger::instance().begin(Serial, AudioLogger::Info); 

  // setup filters for all available channels
  inFiltered.setFilter(0, new FIR<float>(coef));
  inFiltered.setFilter(1, new FIR<float>(coef));

  // start I2S input and output
  Serial.println("starting KIT...");
  auto config = i2s.defaultConfig(RXTX_MODE);
  config.sample_rate = sample_rate; 
  i2s.begin(config);

  Serial.println("KIT started...");
}

// Arduino loop - copy sound to out 
void loop() {
  copier.copy();
}
```
The __first type parameter__ of the [FilteredStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_filtered_stream.html) specifies the __data format of the audio data__. On the ESP32 we usually deal with 16 bit signed integers hence we use __int16_t__. The __second typed parameter__ specifies the data type, that is used to specify the __filter parameters__ and do the __filter calculations__: float might be a good choice here. Then we pass the stream on which we want to apply the filter to as the __first parameter__ to the constructor. The __second parameter__ specifies the __number of channels__. When we use I2S we always get 2 channels!

We need to define separate filters for each channel: so ```inFiltered.setFilter(0, new FIR<float>(coef));``` is assigning a FIR filter to the channel 0 and ```inFiltered.setFilter(1, new FIR<float>(coef));``` is assigning a FIR filter to the channel 1.

If you only ever need a single channel, [Converter1Channel](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_converter1_channel.html) is a lighter-weight alternative to `FilteredStream` that takes just one `Filter<T>&` instead of a per-channel array.

## Filter Data Type and Filter Values
The most challenging step is to design your filter and determine the corresponding filter input values.
There a quite a few online filter design tools: I can recommend [https://fiiir.com/](https://fiiir.com/).

Usually the filter values are proposed as real numbers (in the range between 0.0 and 1.0). To keep things simple I recommend that you use floats as a starting point when designing your filter:

```C++
FilteredStream<int16_t, float> inFiltered(kit, channels); 
float coef[] = { 0.0209967345, 0.0960112308, 0.1460005493, 0.0960112308, 0.0209967345};
inFiltered.setFilter(0, new FIR<float>(coef));
```

When moving to an integer data type you could potentially run into calculation overflows. So you should start with a integer type which is bigger then the audio data. Because the parameters will need to be provided as integers as well, we apply a factor: 32767.

```C++
FilteredStream<int16_t, int32_t> inFiltered(kit, channels); 
int32_t coef[] = { 688, 3146, 4784, 3146, 688};
inFiltered.setFilter(0, new FIR<int32>(coef, 32767));
```
Here is an overview of the processing times of 44100 samples with a 137 TAP (parameter) FIR filter by data type:

|Type    | ESP32  | RP2040  | RP2350 ARM | RP2350 RISC
|--------|--------|---------|------------|------------
|int32_t | 318 ms | 717 ms  | 380 ms     | 420 ms
|int64_t | 788 ms | 2637 ms | 937 ms     | 901 ms
|float   | 264 ms | 8660 ms | 377 ms     | 3944 ms
|double  | 4607 ms| 14843 ms| 2342 ms    | 14039 ms

With the current filter implementation we recommend to use floats on an ESP32. Doubles are too slow to be useful for real time processing and ints are not providing any advantage and have potentially rounding issues. Please note that many online filter generators are generating code with doubles!

On microcontrollers without an FPU, `q1_14_t` and `soft_float_t` are two more options that avoid native float instructions while keeping float-like ergonomics -- see [Fixed-Point and Software-Float Filter Types](#fixed-point-and-software-float-filter-types) below.

The related test sketch can be found [here](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/tests/filters/test-filter).

## FIR Filter 

We provide a finite impulse response (FIR) filter

```C++
const float b_coefficients[] = { b_0, b_1, b_2, ... , b_N };
...
inFiltered.setFilter(0, new FIR<float>(b_coefficients));

```

## IIR Filter

We also support a infinite impulse response (IIR) filter
```C++
const float b_coefficients[] = { b_0, b_1, b_2, ... , b_P };
const float a_coefficients[] = { a_0, a_1, a_2, ... , a_Q };
...
inFiltered.setFilter(0, new IIR<float>(b_coefficients, a_coefficients));
```
## BiQuadDF1 
A first order BiQuadratic filter implementation.
```C++
const double b_coefficients[] = { b_0, b_1, b_2 };
const double a_coefficients[] = { a_0, a_1, a_2 };
...
inFiltered.setFilter(0, new BiQuadDF1<float>(b_coefficients, a_coefficients));
```

## BiQuadDF2
When dealing with high-order IIR filters, they can get unstable. To prevent this, BiQuadratic filters (second order) are used.

```C++
const double b_coefficients[] = { b_0, b_1, b_2 };
const double a_coefficients[] = { a_0, a_1, a_2 };
...
inFiltered.setFilter(0, new BiQuadDF2<float>(b_coefficients, a_coefficients));
```

## Ready-made Low-Pass, High-Pass, Band-Pass, Notch and Shelf Filters

If you don't want to derive BiQuad coefficients yourself, `Filter.h` also provides named second-order filters that compute their own coefficients (using the [Audio EQ Cookbook](https://www.w3.org/2011/audio/audio-eq-cookbook.html) formulas) from a frequency, sample rate and Q/gain -- no external filter-design tool needed:

| Class | Purpose | Constructor |
|-------|---------|--------------|
| `LowPassFilter<T>` | attenuates above the cutoff frequency | `LowPassFilter(float frequency, float sampleRate, float q = 0.7071f)` |
| `HighPassFilter<T>` | attenuates below the cutoff frequency | `HighPassFilter(float frequency, float sampleRate, float q = 0.7071f)` |
| `BandPassFilter<T>` | passes a band around the center frequency | `BandPassFilter(float frequency, float sampleRate, float q = 1.0f)` |
| `NotchFilter<T>` | rejects a band around the center frequency (e.g. 50/60Hz hum) | `NotchFilter(float frequency, float sampleRate, float q = 1.0f)` |
| `LowShelfFilter<T>` | boosts/cuts below the shelf frequency by `gain` dB | `LowShelfFilter(float frequency, float sampleRate, float gain, float slope = 1.0f)` |
| `HighShelfFilter<T>` | boosts/cuts above the shelf frequency by `gain` dB | `HighShelfFilter(float frequency, float sampleRate, float gain, float slope = 1.0f)` |

```C++
inFiltered.setFilter(0, new LowPassFilter<float>(2000.0f, sample_rate));   // 2kHz low-pass, Butterworth Q
inFiltered.setFilter(1, new NotchFilter<float>(60.0f, sample_rate, 10.0f)); // reject 60Hz hum
```

Each of these is built on `BiQuadDF2`. For every one of them (except the shelf filters, see below) there is also a `...DF1` variant (`LowPassFilterDF1`, `HighPassFilterDF1`, `BandPassFilterDF1`, `NotchFilterDF1`) built on `BiQuadDF1` instead, with the __same constructor signature and the same computed coefficients__. Use the `DF1` variant instead of the plain one whenever `T` is a bounded fixed-point type such as `q1_14_t`: `BiQuadDF2`'s single delay line can need far more dynamic range than the signal itself at low cutoff/sample-rate ratios and will saturate in a bounded type, while `BiQuadDF1`'s separate input/output delay lines stay within the signal's own range.

`LowShelfFilterDF1`/`HighShelfFilterDF1` also exist, but switching to DF1 does __not__ make shelf filters safe for `q1_14_t`: their coefficients scale with the linear gain factor and can exceed a bounded type's range at just a few dB of gain, regardless of DF1 vs DF2. If a coefficient doesn't fit in `T`, `begin()` logs an `LOGE` warning -- watch for it rather than assuming it worked.

You can also call `begin(...)` again on an existing instance to retune a filter at runtime (e.g. changing the cutoff frequency), without having to allocate a new one.

## SOSFilter

Instead of manually cascading BiQuad filters, you can use a Second Order Sections filter (SOS).

```C++
const double sosmatrix[][6] = {
    {b1_0, b1_1, b1_2,  a1_0, a1_1, a1_2 },
    {b2_0, b2_1, b2_2,  a2_0, a2_1, a2_2 }
};
const double gainarray[] = {1, 1};
...
inFiltered.setFilter(0, new SOSFilter<float,2> filter(sosmatrix, gainarray));
```

## Median Filter

`MedianFilter<T>` replaces each sample with the median of the last N samples (N must be odd, default 7). It's not a frequency filter -- it doesn't touch the signal's spectrum -- but it's very effective at removing spikes and "salt-and-pepper" impulse noise (e.g. from a noisy ADC) without the smearing a low-pass filter would introduce.

```C++
inFiltered.setFilter(0, new MedianFilter<int16_t>(7));
```

## NoFilter

`NoFilter<T>` is a pass-through placeholder: `process(in)` just returns `in` unchanged. Use it when a `Filter<T>*`/`Filter<T>&` is required by an API (e.g. one channel of a `FilteredStream`) but you don't want that channel processed.

```C++
inFiltered.setFilter(1, new NoFilter<float>()); // leave channel 1 untouched
```

## Chained Filters 

We can chain multiple filters, so that they are processed in sequence.
```C++
const float coef[] = { b_0, b_1, b_2, ... , b_N };
const float coef1[] = { b_10, b_11, b_12, ... , b_1N };
...
inFiltered.setFilter(0, new FilterChain<float, 2>({new FIR<float>(coef),new FIR<float>(coef1)}));
```

## Fixed-Point and Software-Float Filter Types

All the filters above are templated on the sample/coefficient type `T`, so on a microcontroller without an FPU you can plug in a numeric type that emulates float-like behavior using only integer arithmetic, instead of `float`/`double` or a plain scaled integer.

### q1_14_t

[q1_14_t](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1q1__14__t.html) is a fixed-point Q1.14 number: a plain 16-bit signed integer holding 1 integer bit and 14 fractional bits (`value = raw / 16384.0`), covering the range `[-2.0, 1.99993896484375]` with a resolution of about `6.1e-5`, using only integer add/sub/mul/div. It's fully operator-overloaded (`+ - * / < > ==`, implicit conversion to/from `float`), so it's a drop-in replacement for `float` as a `Filter<T>`/`FilteredStream<T, TF>` arithmetic type.

`FilteredStream<int16_t, q1_14_t>` (and `int24_t`/`int32_t`) automatically rescales raw PCM samples into and out of the bounded Q1.14 range via a bit shift -- a plain cast would otherwise misinterpret e.g. a raw magnitude of `20000` as the (saturating) Q1.14 value `20000/16384`.

```C++
FilteredStream<int16_t, q1_14_t> inFiltered(i2s, channels);
// use the DF1 variant: q1_14_t's bounded [-2,2) range needs BiQuadDF1's
// bounded delay lines, not BiQuadDF2's, at this sample rate/cutoff
inFiltered.setFilter(0, new LowPassFilterDF1<q1_14_t>(2000.0f, sample_rate));
```

Because `q1_14_t` only has about 1 bit of headroom above magnitude 1.0, prefer the `...DF1` filter variants (see above) and watch the log for `LOGE` coefficient-range warnings, especially with shelf filters.

### soft_float_t

[soft_float_t](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1soft__float__t.html) is a software float: a real number represented as a 16-bit mantissa plus a 16-bit exponent (`value = mantissa * 2^exponent`), renormalized on every operation using only integer multiply/shift/compare. Unlike `q1_14_t`'s fixed Q-format, it tolerates the same wide dynamic range as `float` (audio samples, FFT magnitudes in the thousands, and fractions near zero all in the same array), at roughly the precision of a 16-bit mantissa. It's also fully operator-overloaded and converts implicitly to/from `float`, so it works as a `Filter<T>` type the same way `float` does -- no `...DF1`-vs-`...DF2` headroom concerns, since it renormalizes instead of saturating.

```C++
FilteredStream<int16_t, soft_float_t> inFiltered(i2s, channels);
inFiltered.setFilter(0, new LowPassFilter<soft_float_t>(2000.0f, sample_rate));
```

`soft_float_t` interprets PCM samples at their raw magnitude (like `T=float`), so no `FilterSampleConverter` specialization or rescaling is needed going in or out of `FilteredStream`, unlike `q1_14_t`.

`soft_float_t` was originally written for [MDFEchoCancellation](AEC:-Automatic-Echo-Cancellation)'s fixed-point acoustic echo canceller, but it's a general-purpose numeric type and works equally well as a `Filter<T>` type.

# Testing Filters
To test the filters, I came up with the following approach. In an Arduino Sketch I generate tones from musical notes from low to high on 2 channels. One channel is unprocessed and the second channel will go thru the low pass filter with a cut off frequency of 2000. The result is stored in a wav file. Then we can do a frequency analysis on each channel in __Audacity__.

- Unprocessed Frequencies:
<img src="https://pschatzmann.github.io/Resources/img/FreqUnfiltered.png" alt="unfiltered" />

- Frequencies after Filter:
<img src="https://pschatzmann.github.io/Resources/img/FreqFiltered.png" alt="filtered" />


# Your Custom Filter

There are plenty of internet sites that help you generate your custom filter code. To use this in our framework all you need to do is to implement a subclass of Filter<T>. In this example we create a filter based on int: 

```C++
class MyFilter : public Filter<int> {
 public:
  Filter() {
     // your initialization
  };
  virtual ~Filter() {
     // your cleanup 
  }
  virtual int process(int in) {
     // add your logic 
  };
};
```
Here is a complete example which is based on code that was generated from http://t-filter.engineerjs.com/

```C++
#include "AudioTools.h"

class MyFilter : public Filter<int> {
 public:
  MyFilter() {
     SampleFilter_init(&sampleFilter);
  };
  virtual ~MyFilter() = default;
  virtual int process(int in) {
     SampleFilter_put(&sampleFilter, in);
     return SampleFilter_get(&sampleFilter);
  };

 protected:
 static const int SAMPLEFILTER_TAP_NUM = 27;

 struct SampleFilter {
  int history[SAMPLEFILTER_TAP_NUM];
  unsigned int last_index;
 } sampleFilter;

 const int filter_taps[SAMPLEFILTER_TAP_NUM] = {
    272,
    449,
    -266,
    -540,
    -55,
    -227,
    -1029,
    745,
    3927,
    1699,
    -5616,
    -6594,
    2766,
    9228,
    2766,
    -6594,
    -5616,
    1699,
    3927,
    745,
    -1029,
    -227,
    -55,
    -540,
    -266,
    449,
    272
  };
  
  void SampleFilter_init(SampleFilter* f) {
    int i;
    for(i = 0; i < SAMPLEFILTER_TAP_NUM; ++i)
      f->history[i] = 0;
    f->last_index = 0;
  }
  
  void SampleFilter_put(SampleFilter* f, int input) {
    f->history[f->last_index++] = input;
    if(f->last_index == SAMPLEFILTER_TAP_NUM)
      f->last_index = 0;
  }
  
  int SampleFilter_get(SampleFilter* f) {
    long long acc = 0;
    int index = f->last_index, i;
    for(i = 0; i < SAMPLEFILTER_TAP_NUM; ++i) {
      index = index != 0 ? index-1 : SAMPLEFILTER_TAP_NUM-1;
      acc += (long long)f->history[index] * filter_taps[i];
    };
    return acc >> 16;
  }

};

```

# See Also

- [Equalizer](Equalizer) -- a ready-made 3-band equalizer stream built on these same BiQuad filters.
