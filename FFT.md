The Fast Fourier Transform (FFT) is a mathematical operation that changes the domain (x-axis) of a signal from time to frequency. This is particularly useful for determining the frequency of a signal or for decomposing a signal consisting of multiple frequencies. In other words: you feed an audio signal and get the __frequencies__ and the corresponding __strength as a result__. That's very handy e.g. if you want to determine the related musical notes that are played.

<img src="https://www.pschatzmann.ch/wp-content/uploads/2022/04/FFT-Time-Frequency-View-540-300x210.png" alt="" width="300" height="210" class="alignnone size-medium wp-image-4614" />

## Length and Stride

The __length__ defines the number of samples that are used to run the FFT. The length must be a value of the power of 2 (e.g. 1024). This parameter impacts 

- the calculation speed and frequency of calculation
- the memory which is needed 
- the frequency resolution of the result (number of bins)   

The length is determining the __number of frequency bins__ with the following formula: frequency bins = length / 2. A big length is consuming a lot of memory and uses more processing time, so make sure that you __keep the length as small as possible__: 512 might be a good starting value!

The __stride__ defines the number of samples that we use to advance at each step. If we do not define any stride we just consume the samples sequentially:
<img src="https://pschatzmann.github.io/Resources/img/fft1.jpg" alt="FFT1" />

If we define a stride, we move ahead in steps as follows

<img src="https://pschatzmann.github.io/Resources/img/fft2.jpg" alt="FFT1" />

As you can see in the image above the last length-stride samples are reprocessed with each step.


## RealFFT

In our framework we can use the [AudioRealFFT](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_audio_real_f_f_t.html) class as copy destination. 
You start the processing by calling the begin method which is expecting [configuration information](https://pschatzmann.github.io/arduino-audio-tools/structaudio__tools_1_1_audio_f_f_t_config.html) where we define the __length__ and __stride__. We also need to provide the regular __audio parameters__ (channels, sample_rate, bits_per_sample). Finally we can define a __callback method__ which will be called when we get a new result. 

In order to determine the result 

- we can use the __result()__ method which provides the best [AudioFFTResult](https://pschatzmann.github.io/arduino-audio-tools/structaudio__tools_1_1_audio_f_f_t_result.html) or 
- if we want to get the N best values we can call the __resultArray()__ method to which we pass an array of AudioFFTResult.
- The __magnitudes()__ method returns the array of all magnitudes and has the length that can be determinded by the size() method. You can determine the corresponding frequencies by calling __frequency(int idx)__
- If you are limited on memory you can loop from 0 to size() and call the __magnitude(int idx)__ and __frequency(int idx)__ methods instead.

The __AudioFFTResult__ contains

- the _frequency_
- the _magnitude_ (of the frequency)
- the musical note which is corresponding to the frequency (_frequencyAsNote()_)

An [example can be found on Github](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/streams-audiokit-fft/streams-audiokit-fft.ino)


## Window Functions
FFT windows reduce the effects of leakage but can not eliminate leakage entirely. In effect, they only change the shape of the leakage. In addition, each type of window affects the spectrum in a slightly different way. For further details, I recommend to consult [Wikipedia](https://en.wikipedia.org/wiki/Window_function). We support the the following [Window Functions](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_window_function.html), but you can easily add your own subclasses. If you have enough memory, I recommend that you use the buffered implementation:

```C++
#include "AudioTools.h"
#include "AudioTools/FFT/AudioRealFFT.h" // using RealFFT

RealFFT fft;
auto cfg = fft.defaultConfig();
// buffered
cfg.window_function = new BufferedWindow(new Hamming());
// not buffered
cfg.window_function = new Hamming();
```
## Channels
FFT can only be executed on one channel. If you provide autio with multiple channels you need to indicate which channel should be used to analyse the data. By default we use the first channel (= 0)

```C++
cfg.channel_used = 0;
```

## Other FFT Implementation

Alternatively you can use the __KissFFT__, __ESP32-FFT__ or __fixedpoint-fft__ which need to be __installed separately__:
Some additional implementations are based on [ARM CMSIS DSP](https://arm-software.github.io/CMSIS_5/DSP/index.html) and [Espressif DSP Library](https://docs.espressif.com/projects/esp-dsp/en/latest/esp-dsp-library.html) which are part of the corresponding Arduino implementations.

-----------------------------------------------------------------------
 Ext Library |Include                   | Class Name   | Comment
-------------|--------------------------|--------------|---------------
 n/a            | AudioTools/FFT/AudioRealFFT.h | AudioRealFFT | included in AudioTools
 [KissFFT Library](https://github.com/pschatzmann/kissfft)   | AudioTools/FFT/AudioKissFFT.h  | AudioKissFFT |
 [ESP32-FFT](https://github.com/pschatzmann/esp32-fft) | AudioTools/FFT/AudioESP32FFT.h | AudioESP32FFT | 
 [fixedpoint-fft](https://github.com/pschatzmann/fixedpoint-fft) | AudioTools/FFT/AudioFixedFFT.h | AudioFixedFFT | specify calc type as template param 
 n/a            | AudioTools/FFT/AudioEspressifFFT.h | AudioEspressifFFT | included in Arduino (esp-dsp)
 n/a            | AudioTools/FFT/AudioCmsisFFT.h | AudioCmsisFFT | Included in Arduino RP2040

Or you can easily integrate your own implementation. Just have a look how the above includes have been implemented.

## Performance

I created some [test cases](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/tests/fft) to measure the speed of FFT. The table below gives the speed in __ms of fft with 4096 samples__: 

<TABLE CELLSPACING="0" COLS="3" BORDER="0">
	<COLGROUP WIDTH="154"></COLGROUP>
	<COLGROUP SPAN="2" WIDTH="115"></COLGROUP>
	<TR>
		<TD HEIGHT="23" ALIGN="LEFT"><BR></TD>
		<TD ALIGN="RIGHT"><b>ESP32</b></TD>
		<TD ALIGN="RIGHT"><b>ESP32-S3</b></TD>
		<TD ALIGN="RIGHT"><b>STM32F411</b></TD>
		<TD ALIGN="RIGHT"><b>RP2040</b></TD>
		<TD ALIGN="RIGHT"><b>STM32H743</b></TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT">AudioRealFFT</TD>
		<TD ALIGN="RIGHT">3.3</TD>
		<TD ALIGN="RIGHT">2.6</TD>
		<TD ALIGN="RIGHT">12.1</TD>
		<TD ALIGN="RIGHT">71.0</TD>
		<TD ALIGN="RIGHT">1.1</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT">AudioKissFFT</TD>
		<TD ALIGN="RIGHT">5.9</TD>
		<TD ALIGN="RIGHT">n/a</TD>
		<TD ALIGN="RIGHT">26.9</TD>
		<TD ALIGN="RIGHT">20.5</TD>
		<TD ALIGN="RIGHT">2.8</TD>
	</TR>
	<TR>
		<TD HEIGHT="23" ALIGN="LEFT">AudioESP32FFT</TD>
		<TD ALIGN="RIGHT">1.1</TD>
		<TD ALIGN="RIGHT">1.25</TD>
		<TD ALIGN="RIGHT">5.9</TD>
		<TD ALIGN="RIGHT">68.2</TD>
		<TD ALIGN="RIGHT">1.0</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT">AudioCmsisFFT</TD>
		<TD ALIGN="RIGHT">n/a</TD>
		<TD ALIGN="RIGHT">n/a</TD>
		<TD ALIGN="RIGHT">8.2</TD>
		<TD ALIGN="RIGHT">86.1</TD>
		<TD ALIGN="RIGHT">1.0</TD>
	</TR>
	<TR>
		<TD HEIGHT="22" ALIGN="LEFT">AudioEspressifFFT</TD>
		<TD ALIGN="RIGHT">3.5</TD>
		<TD ALIGN="RIGHT">3.2</TD>
		<TD ALIGN="RIGHT">n/a</TD>
		<TD ALIGN="RIGHT">n/a</TD>
		<TD ALIGN="RIGHT">n/a</TD>
	</TR>

</TABLE>

Please note, that the performance of the different libraries dependes on the sample size. AudioRealFFT seems to perform better, with bigger values!

## Inverse FFT

The inverse FFT is generating audio samples in the time domain from the spektrum information. This functionality is executed automatically when we read the data from the fft source: The spektrum information can be set in the callback.

This implementation also supports a stride and a window function: the samples are combined using the overlap add method.

Here is an example that generates a tone across the full spektrum:

```C++

#include "AudioTools.h"
#include "AudioTools/FFT/AudioRealFFT.h" // using RealFFT

AudioInfo info(44100, 2, 16);
AudioRealFFT afft; // or AudioKissFFT
//CsvOutput<int16_t> out(Serial);
I2SStream out;
StreamCopy copier(out, afft);
int bin_idx = 0;

// privide fft data
void fftFillData(AudioFFTBase &fft) {
  fft.clearBins();
  FFTBin bin{1.0f,1.0f};
  fft.setBin(bin_idx, bin);

  // restart from first bin
  if (++bin_idx>=fft.size()) bin_idx = 0;
}

void setup() {
  AudioToolsLogger.begin(Serial, AudioToolsLogLevel::Warning);

  // Setup FFT
  auto tcfg = afft.defaultConfig(RX_MODE);
  tcfg.copyFrom(info);
  tcfg.length = 1024;
  tcfg.callback = fftFillData;
  afft.begin(tcfg);

  // setup output
  auto ocfg = out.defaultConfig(TX_MODE);
  ocfg.copyFrom(info);
  out.begin(ocfg);
}

void loop() { copier.copy(); }
```
We just copy the data from the fft source to the i2s sink: the fftFillData() callback is just setting the bin that represents the frequency. At each call the bin (and frequency) is increased.   

## Further Information

- see https://github.com/pschatzmann/arduino-audio-tools/discussions/428
- see my [Blogs](https://www.pschatzmann.ch/home/tag/fft/)

