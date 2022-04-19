The Fast Fourier Transform (FFT) is a mathematical operation that changes the domain (x-axis) of a signal from time to frequency. This is particularly useful for determining the frequency of a signal or for decomposing a signal consisting of multiple frequencies. 

In our framework we can use the [AudioFFT](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_audio_f_f_t.html) class as copy destination. In the constructor you pass the array size which defines the number of samples that are used to determine the fft. This also impacts the frequency resolution that we get. The size must be a value of the power of 2 (e.g. 1024). Please note that 2 arrays of floats of that size will be allocated, so this uses quite some memory! 

You start the processing by calling the begin method which is expecting [configuration information](https://pschatzmann.github.io/arduino-audio-tools/html/structaudio__tools_1_1_audio_f_f_t_config.html) we use the regular audio parameters (channels, sample_rate, bits_per_sample) and we can define a callback method which will be called when we get a new result.

In order to determine the result we can use the result() method which provides the best [AudioFFTResult](https://pschatzmann.github.io/arduino-audio-tools/html/structaudio__tools_1_1_audio_f_f_t_result.html) or if we want to get the N best values we can call the resultArray() method to which we pass an array of AudioFFTResult.

The __AudioFFTResult__ contains

- the frequency
- the magnitude (of the frequency)

An [example can be found on Github](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/streams-audiokit-fft/streams-audiokit-fft.ino)