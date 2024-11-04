The staring point for doing speech recognition on an Arduino based board is [TensorFlow Light For Microcontrollers](https://www.tensorflow.org/lite/api_docs) with the example sketch called micro_speech!

I have adapted the MicroSpeech example from TensorFlow Lite to follow the philosophy of this framework. The example uses a Tensorflow model which can recognise the words 'yes' and 'no'. The output stream class is [TfLiteAudioOutput](https://pschatzmann.github.io/arduino-audio-tools/classaudio__tools_1_1_tf_lite_audio_output.html). In the example I am using an ESP32 AudioKit board, but you can replace this with any type of processor with a microphone.

## The Arduino Sketch

Here is the complete Arduino Sketch:

```C++
#include "AudioTools.h"
#include "AudioTools/AudioLibs/AudioBoardStream.h"
#include "AudioTools/AudioLibs/TfLiteAudioStream.h"
#include "model.h"  // tensorflow model

AudioBoardStream in(AudioKitEs8388V1);  // Audio source
TfLiteAudioStream tfl;  // Audio sink
const char* kCategoryLabels[4] = {
    "silence",
    "unknown",
    "yes",
    "no",
};
StreamCopy copier(tfl, in);  // copy mic to tfl
int channels = 1;
int samples_per_second = 16000;

// Command callback handler
void respondToCommand(const char* found_command, uint8_t score,
                      bool is_new_command) {
  if (is_new_command) {
    char buffer[80];
    sprintf(buffer, "Result: %s, score: %d, is_new: %s", found_command, score,
            is_new_command ? "true" : "false");
    Serial.println(buffer);
  }
}

void setup() {
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Warning);

  // input from Audiokit microphone
  auto cfg = in.defaultConfig(RX_MODE);
  cfg.input_device = AUDIO_HAL_ADC_INPUT_LINE2;
  cfg.channels = channels;
  cfg.sample_rate = samples_per_second;
  cfg.use_apll = false;
  cfg.auto_clear = true;
  cfg.buffer_size = 512;
  cfg.buffer_count = 16;
  in.begin(cfg);

  // output to tensorflow
  auto tcfg = tfl.defaultConfig();
  tcfg.setCategories(kCategoryLabels);
  tcfg.channels = channels;
  tcfg.sample_rate = samples_per_second;
  tcfg.kTensorArenaSize = 10 * 1024;
  tcfg.respondToCommand = respondToCommand;
  tcfg.model = g_model;
  tfl.begin(tcfg);
}

void loop() { copier.copy(); }
```
The key information that needs to be provided as configuration to tensorflow are
- number of channels
- sample rate
- kTensorArenaSize
- a callback for handling the responses (respondToCommand)
- the model
- the labels

Like in any other audio sketch, we just need to copy the data from the input to the output class.

## Overall Processing Logic

The __TfLiteAudioOutput__ class uses __Fast Fourier transform__ (FFT) to calculate the FFT result which is an array of frequencies with the length of kFeatureSliceSize using slices (defined by kFeatureSliceStrideMs and kFeatureSliceDurationMs) of audio data. This is then used to update a __spectrogram__ (with the length of kFeatureSliceSize x kFeatureSliceCount). After we added 2 (kSlicesToProcess) new FFT results to the end, we let Tensorflow evaluate the updated spectrogram  to calculate the classification result. These results are post-processed (in the TfLiteRecognizeCommands class) to make sure that the result is stable.  


## Dependencies
- [Arduino Audio Tools](https://github.com/pschatzmann/arduino-audio-tools)
- [tflite-micro-arduino-examples](https://github.com/pschatzmann/tflite-micro-arduino-examples)
- [arduino-audio-driver](https://github.com/pschatzmann/arduino-audio-driver) - Optional if you use an AudioKit board

## Building the Tensorflow Model

Here is the relevant [Jupyter workbook](https://github.com/pschatzmann/Resources/blob/main/tensorflow/train_micro_speech_model.ipynb). I am also providing the [necessary files to run it in Docker](https://github.com/pschatzmann/Resources/tree/main/tensorflow). Just execute ```docker-compose up``` and connect to ```http://localhost:8888```. 

## Github
The full example can be found on [Github](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/examples-audiokit/streams-audiokit-tf)