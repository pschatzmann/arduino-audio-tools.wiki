I am providing a simple [3 Band Equalizer](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_equalizer3_bands.html) which splits the output into 3 frequency bands and let's you midify the weight of each band via it's [configuration object](https://pschatzmann.github.io/arduino-audio-tools/structaudio__tools_1_1_config_equalizer3_bands.html).

The configuration object is passed as reference, so you can update the related parameter values dynamically (e.g. in the loop)

Here is the link to the [corresponding example](https://github.com/pschatzmann/arduino-audio-tools/blob/main/examples/examples-communication/a2dp/basic-a2dp-eq-audiokit/basic-a2dp-eq-audiokit.ino). You just need to wrap the final output and send the output to the equilizer.

