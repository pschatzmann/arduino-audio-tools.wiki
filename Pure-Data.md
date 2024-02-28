Pure Data (or just "Pd") is an open source __visual programming language for multimedia__. Pure Data is developed by Miller Puckette since 1996 and you can find it on [his official website](https://msp.ucsd.edu/) along with the official documentation and other related resources. 

I wanted to have the possibility to run PD sketches on microcontrollers. In order to achieve this I am using the __hvcc hcompiler__ that can translate a pd file to c and c++ code.

Here are the steps to produce a working sketch using the __AudioTools__ library. I am assuming that you have the AudioTools library already installed.

1. Install [PureData](https://puredata.info/) on your desktop
2. Install Python3 and hvcc with ```pip3 install hvcc```
3. __Start PureData__ and define your audio. I was using a minimum example which outputs a sine tone

![image](https://github.com/pschatzmann/arduino-audio-tools/assets/2078916/c2e0f48e-5418-46b5-bd94-188b3b3033e9)

4. __Save it as a file__: The file content of test.pd was:
```
#N canvas 349 94 450 300 12;
#X obj 134 65 osc~ 220;
#X obj 132 178 dac~;
#X connect 0 0 1 0;
```
5. Now you can __generate the c and c++ code__ with ```hvcc -n <name> <pd-file> ``` e.g. ```hvcc -n test test.pd```. The -n parameter gives your generated code a unique name.
6. Create a new __Arduino Sketch__:

```C++
#include "AudioLibs/AudioBoardStream.h"  // install https://github.com/pschatzmann/arduino-audio-driver
#include "AudioLibs/PureDataStream.h"
#include "AudioTools.h"
#include "Heavy_test.hpp"  // import before PureDataStream!

Heavy_test pd_test(44100);
PureDataStream pd(pd_test);
AudioBoardStream out(AudioKitEs8388V1);
StreamCopy copier(out, pd);  // copy kit to kit

void setup() {
  Serial.begin(115200);
  AudioLogger::instance().begin(Serial, AudioLogger::Warning);

  // setup pd
  pd.begin();

  // setup output
  auto cfg = out.defaultConfig(TX_MODE);
  cfg.sd_active = false;
  cfg.copyFrom(pd.audioInfo());
  out.begin(cfg);
}

void loop() { copier.copy(); }
```

Here you can find further information on [how to use the Heavy API](https://github.com/Wasted-Audio/hvcc?tab=readme-ov-file)  

8. __Save__ the sketch and then __close__ it!
9. __Copy__ the generated files from the c subdirectory to the sketch directory.
10. Open the project in Arduino, compile and __deploy__ it on your microcontroller.