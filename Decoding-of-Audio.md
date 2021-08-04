The API for decoding Audio should be also quite intuitive. Here is an example which decodes a WAV file and prints the result to the Serial monitor as CSV using the [EncodedAudioStream](https://pschatzmann.github.io/arduino-audio-tools/html/classaudio__tools_1_1_encoded_audio_stream.html) class:

```
MemoryStream wav(knghtsng_wav, knghtsng_wav_len); // Audio data in flash
CsvStream<int16_t> out(Serial);  // final output to CSV stream 
EncodedAudioStream dec(out, new MP3DecoderMini()); // Decoder stream
StreamCopy copier(dec, wav);    // copy in to out

void setup(){
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Info);  
  dec.setNotifyAudioChange(out);
  dec.begin();
  wav.begin();
}

void loop(){
  if (wav) {
    copier.copy();
  } else {
    auto info = dec.decoder().audioInfo();
    LOGI("The audio rate from the wav file is %d", info.sample_rate);
    LOGI("The channels from the wav file is %d", info.channels);
    stop();
  }
} 
```
The EncodedAudioStream class is used a copy source. With the command ```dec.setNotifyAudioChange(out);``` we make sure that audio information is updated in the target from the information contained in the wav file.

The full source code can be found in the [examples directory](https://github.com/pschatzmann/arduino-audio-tools/tree/main/examples/streams-memory_wav-serial)
