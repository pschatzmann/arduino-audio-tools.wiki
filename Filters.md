I am providing the following Filter implementations:
- IIR Filter
- FIR Filter
- Bi-Quad Filter (first and second order)
- Second Order Filter
- A Chain of Filters

Here is the [link to the documentation](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_filter.html) 

You will usually use these filter classes together with the [FilteredStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_filtered_stream.html) class.

## Filter Example
Here is an example using the [AudioKit](https://github.com/pschatzmann/arduino-audiokit) which supports both I2S input and output on the same channel:

```
#include "AudioTools.h"
#include "AudioLibs/AudioKit.h"
 
uint16_t sample_rate=44100;
uint16_t channels = 2;
AudioKitStream kit;

So this example reads the audio data from the 

// copy filtered values
FilteredStream<int16_t, float> inFiltered(kit, channels);  // Defiles the filter as BaseConverter
StreamCopy copier(kit, inFiltered);  // copies filtered audio to output

// define FIR filter
float coef[] = { 0.021, 0.096, 0.146, 0.096, 0.021};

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
  auto config = kit.defaultConfig(RX_TX_MODE);
  config.sample_rate = sample_rate; 
  config.sd_active = false;
  config.input_device = AUDIO_HAL_ADC_INPUT_LINE2;
  kit.begin(config);

  Serial.println("KIT started...");
}

// Arduino loop - copy sound to out 
void loop() {
  copier.copy();
}

```
The __first type parameter__ of the [FilteredStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_filtered_stream.html) specifies the data format of the audio data. On the ESP32 we usually deal with 16 bit signed integers hence we use __int16_t__. The __second typed parameter__ specifies the data type, that is used to do the filter calculations: float might be a good choice here. Then we pass the stream on which we want to apply the filter to as the __first parameter__ to the constructor. The __second parameter__ specifies the __number of channels__. When we use I2S we always get 2 channels!

We need to define separate filters for each channel: so ```inFiltered.setFilter(0, new FIR<float>(coef));``` is assigning a FIR filter to the channel 0.

So this example is reading the audio data from AUDIO_HAL_ADC_INPUT_LINE2, applies a FIR filter on each of the 2 channels and writes the output to the built in amplifier.

## FIR Filter 

We provide a finite impulse response (FIR) filter

```
const float b_coefficients[] = { b_0, b_1, b_2, ... , b_N };
...
inFiltered.setFilter(0, new FIR<float>(b_coefficients));

```

## IIR Filter

We also support a infinite impulse response (IIR) filter
```
const float b_coefficients[] = { b_0, b_1, b_2, ... , b_P };
const float a_coefficients[] = { a_0, a_1, a_2, ... , a_Q };
...
inFiltered.setFilter(0, new IIR<float>(b_coefficients, a_coefficients));
```
## BiQuadDF1 
A first order BiQuadratic filter implementation.
```
const double b_coefficients[] = { b_0, b_1, b_2 };
const double a_coefficients[] = { a_0, a_1, a_2 };
...
inFiltered.setFilter(0, new BiQuadDF1<float>(b_coefficients, a_coefficients));
```

## BiQuadDF2
When dealing with high-order IIR filters, they can get unstable. To prevent this, BiQuadratic filters (second order) are used.

```
const double b_coefficients[] = { b_0, b_1, b_2 };
const double a_coefficients[] = { a_0, a_1, a_2 };
...
inFiltered.setFilter(0, new BiQuadDF2<float>(b_coefficients, a_coefficients));
```

## SOSFilter
Instead of manually cascading BiQuad filters, you can use a Second Order Sections filter (SOS).

```
const double sosmatrix[][6] = {
    {b1_0, b1_1, b1_2,  a1_0, a1_1, a1_2 },
    {b2_0, b2_1, b2_2,  a2_0, a2_1, a2_2 }
};
const double gainarray[] = {1, 1};
...
inFiltered.setFilter(0, new SOSFilter<float,2> filter(sosmatrix, gainarray));
```

## Chained Filters 

We can chain multiple filters, so that they are processed in sequence.
```
const float coef[] = { b_0, b_1, b_2, ... , b_N };
const float coef1[] = { b_10, b_11, b_12, ... , b_1N };
...
inFiltered.setFilter(0, new FilterChain<float, 2>({new FIR<float>(coef),new FIR<float>(coef1)}));

```






