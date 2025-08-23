## Splitting Audio - Sending Audio to Multiple Destinations
Instead of copying the audio to a single destination you can use the [MultiOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_multi_output.html) class and add multiple final output classes to it: e.g. a [I2SStream](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_i2_s_stream.html) and the [VolumeMeter](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_volume_meter.html) class which measures the volume. 

You can define the outputs in the constructor or you can define them by calling the add method.

Here are some examples: 
- [example with 2 outputs](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/http-client/streams-url_mp3-metadata2/streams-url_mp3-metadata2.ino)
- [example using add](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/streams-audiokit-multioutput/streams-audiokit-multioutput.ino)
- [example with webserver](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/streams-audiokit-multioutput-server/streams-audiokit-multioutput-server.ino)


## Combining Audio  
### Mixing Multiple Inputs into One Output

You can use the [InputMixer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_input_mixer.html) class to combine multiple inputs into one output. Just add the Sources that need to be mixed to the Mixer and use it as __copy source__. Note that this is however only working if the basic audio input is in PCM format and is the same across all inputs:
- number of channels
- bits per sample
- sample rate

Here is a simple [InputMixer example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/streams-generator_inputmixer-audiokit/streams-generator_inputmixer-audiokit.ino)

### Mixing Multiple Outputs into One Output

You can use the [OutputMixer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_output_mixer.html) class to mix multiple outputs into one single output. You need to define the total number of outputs and then write the data for each output to the mixer. Note that this is however only working if the basic audio output is in PCM format and the same across all outputs:
- number of channels
- bits per sample
- sample rate

Please note that mixing on the output side is quite challenging and requires some additional memory. You also need to make sure that the __write size of each output component__ is identical: This can be achieved e.g. with individual StreamCopy objects for each component. If a component consists of a whole chain you can use a BufferedStream as last element of the chain to enforce a consistent write size.

The above approach works perfectly for PCM data. As soon as a __decoder__ is involved things will get more complicated because the decoder usually provies __verly large batches of data__. In this case the following approach is recommended: send the output of the decoder to a __BufferedStream__ which spits up the data and it's output to a __CallbackStream__. Finally you can call the mixing writes in the write callback.

Here is a simple [OutputMixer example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-audiokit/streams-generator_outputmixer-audiokit/streams-generator_outputmixer-audiokit.ino)

### Merging Multiple Inputs

You can use the [InputMerge](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_input_merge.html) class to merge (=combine) multiple input streams (with one or multiple channels) into a n channels result signal. For each input stream you need to indicate how many channels it has! 

Here is a simple [Merging Example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-stream/streams-generator-merge-pwm/streams-generator-merge-pwm.ino)

### Splitting Multiple Channels into Mono Signals

You can use the [ChannelSplitOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_channel_split_output.html) class to extract a mono channel from a stereo signal or to split the stereo signal into two separate mono signals. Just define for each relevant channel your selected output class.

### Splitting Multiple Channels 

The [ChannelsSelectOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_channels_select_output.html) class can be used do extract one or multiple channels to one or more outputs. Just select the channels: e.g. 2,3 creates a stereo signal consisting of channel 2 and channel 3. 

### Further Information

- [Mixing Output from a A2DP Sink with a Sine Signal](https://www.pschatzmann.ch/home/2023/07/08/esp32-mixing-a2dp-with-a-sine-signal/)