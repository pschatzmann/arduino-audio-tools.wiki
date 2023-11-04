I have implemented some simple functionality to resample from an input rate to a output rate. This can be achieved with the help of the [ResampleStream class](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_resample_stream.html). The resampling is done with the help of the step_size parameter. In an earlier version I was only supporting integer values, but I refactored the class to support a __floating point step size__:

- If step_size is > 1.0 we perform an __upsamping__ and the pitch gets higher
- If step_size is < 1.0  we perform an __downsamping__ and the pitch gets lower.

There are quite a few other possibilities to specify the resampling: please have a look at the different begin methods in [the class documentation](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_resample_stream.html).

We can resample both on the __input and on the output__ side:

## Resampling of Input

We wrap the original input stream in a ResampleStream. In the configuration we indicate the from rate and the target rate. In this example we perform a upsampling because the target rate is 1.5 times the input rate.
```C++
uint16_t sample_rate=44100;
uint8_t channels = 2;                                      // The stream will have 2 channels 
SineWaveGenerator<int16_t> sineWave(32000);                // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> sound(sineWave);             // Stream generated from sine wave
ResampleStreamT<int16_t> resample(sound);
CsvStream<int16_t> out(Serial); 
StreamCopy copier(out, resample);                        // copies sound to out

// Arduino Setup
void setup(void) {  
  // Open Serial 
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);

  // define resampling info
  auto rcfg = resample.defaultConfig();
  rcfg.channels = channels;
  rcrg.step_size = 1.5;
  resample.begin(rcfg);

  // Define CSV Output
  auto config = out.defaultConfig();
  config.sample_rate = sample_rate; 
  config.channels = channels;
  out.begin(config);

  // Setup sine wave
  sineWave.begin(channels, sample_rate, N_B4);
  Serial.println("started...");
}

// Arduino loop - copy sound to out 
void loop() {
  copier.copy();
}

```

## Resampling of Output

We can achieve the same result on the output side: We wrap the target output stream in a ResampleStream. In the configuration we indicate the from rate and the target rate. In this example we perform a upsampling because the target rate is 1.5 times the input rate.
```C++
uint16_t sample_rate=44100;
uint8_t channels = 2;                                      // The stream will have 2 channels 
SineWaveGenerator<int16_t> sineWave(32000);                // subclass of SoundGenerator with max amplitude of 32000
GeneratedSoundStream<int16_t> in(sineWave);             // Stream generated from sine wave
CsvStream<int16_t> out(Serial); 
ResampleStreamT<int16_t> resample(out);
StreamCopy copier(resample, in);                        // copies sound to out

// Arduino Setup
void setup(void) {  
  // Open Serial 
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);

  // define resampling info
  auto rcfg = resample.defaultConfig();
  rcfg.channels = channels;
  rcrg.step_size = 1.5;
  resample.begin(rcfg);

  // Define CSV Output
  auto config = out.defaultConfig();
  config.sample_rate = sample_rate; 
  config.channels = channels;
  out.begin(config);

  // Setup sine wave
  sineWave.begin(channels, sample_rate, N_B4);
  Serial.println("started...");
}

// Arduino loop - copy sound to out 
void loop() {
  copier.copy();
}

```
Instead of using the typed ResampleStreamT you can use the untyped variant ResampleStream, but you need to make sure that the bits_per_sample are defined correctly in the configuration!
