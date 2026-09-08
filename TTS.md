# A Tour of My Text-to-Speech Libraries for Microcontrollers

Over the past few years I've built up a small ecosystem of C/C++ libraries that bring Text-to-Speech (TTS) to microcontrollers like the ESP32. There's no single "one size fits all" solution for speech synthesis on embedded devices — the right approach depends heavily on your available flash, RAM, CPU budget, and how natural you need the voice to sound. So instead of one library, I've ended up with seven, each exploring a different point on the tradeoff curve between quality, size, and speed.

Here's an overview of each one, roughly ordered from "lightest and most robotic" to "heaviest and most natural."

## [arduino-SAM](https://github.com/pschatzmann/arduino-SAM) — Software Automatic Mouth

A port of the classic 1982 "Software Automatic Mouth" speech synthesizer — the same engine behind the iconic C64 speech demos. It's tiny, extremely fast, and produces that unmistakable retro robotic voice. If you want speech on the smallest possible microcontroller with minimal flash and no dependency on pre-recorded audio, this is about as lean as it gets.

## [arduino-flite](https://github.com/pschatzmann/arduino-flite) — Flite (Festival-Lite)

A port of [Flite](http://www.festvox.org/flite/), a small, fast, portable speech synthesis engine derived from the Festival and FestVox projects at Carnegie Mellon. Flite produces clearer, more intelligible speech than SAM while still being compact enough to run on an Arduino-class device. It's a solid middle ground when you need understandable speech but don't have the resources for a full TTS engine.

## [arduino-espeak-ng](https://github.com/pschatzmann/arduino-espeak-ng) — eSpeak NG

A port of [eSpeak NG](https://github.com/espeak-ng/espeak-ng), a mature, formant-based open-source speech synthesizer supporting over a hundred languages and accents. This is the most feature-complete "classic" TTS engine in the collection — if you need multilingual support and configurable voices rather than just English, eSpeak NG is the go-to. It's my most popular TTS repo, and for good reason: it's a genuinely capable engine that happens to also run on embedded hardware.

## [arduino-simple-tts](https://github.com/pschatzmann/arduino-simple-tts) — Pre-recorded Audio TTS

Sometimes you don't need a synthesis engine at all. `arduino-simple-tts` takes a different, pragmatic approach: it stitches together pre-recorded audio snippets (words, phrases, numbers) to construct spoken output. This trades flexibility for quality — since the audio is pre-recorded (e.g., professionally voiced or generated offline by a neural TTS system), the result sounds far more natural than any real-time formant synthesizer, at the cost of needing storage for the audio assets and being limited to a known vocabulary.

## [TTS](https://github.com/pschatzmann/TTS) — Arduino Text-to-Speech Library

My original, more general-purpose Arduino TTS library. It provides a common abstraction layer that can wrap different underlying synthesis approaches, making it easier to swap engines without rewriting application code.

## [TinyTTS](https://github.com/pschatzmann/TinyTTS) — Neural TTS Proof of Concept

A proof-of-concept exploring whether a genuinely *neural* TTS model can run on a microcontroller. This is the experimental edge of the collection — moving beyond rule-based/formant synthesis (SAM, Flite, eSpeak) toward the kind of neural approaches that power modern, natural-sounding voice assistants, but squeezed down to fit embedded constraints.

## [TinyTTSTools](https://github.com/pschatzmann/TinyTTSTools) — Header-only Neural TTS Library

The natural evolution of the TinyTTS proof of concept: a header-only C++ library that makes it practical to actually integrate neural TTS into a microcontroller project. Being header-only keeps integration simple (no separate build step, just drop in the headers), which matters a lot in the embedded/Arduino ecosystem where build systems vary widely.

## Choosing the Right Library

| Library | Approach | Best for |
|---|---|---|
| arduino-SAM | Formant synthesis (SAM) | Smallest footprint, retro voice |
| arduino-flite | Formant/diphone synthesis (Flite) | Clear speech, low resources |
| arduino-espeak-ng | Formant synthesis (eSpeak NG) | Multilingual, many voices |
| arduino-simple-tts | Pre-recorded audio | Best voice quality, fixed vocabulary |
| TTS | Abstraction layer | Engine-agnostic Arduino projects |
| TinyTTS | Neural TTS (PoC) | Experimenting with neural synthesis |
| TinyTTSTools | Neural TTS (header-only) | Production-ready neural TTS on MCUs |

If your project just needs to announce a handful of fixed messages ("Door open", "Battery low"), `arduino-simple-tts` will give you the best sounding results with the least CPU effort. If you need to speak arbitrary, dynamic text, one of the synthesis engines — SAM, Flite, or eSpeak NG — is the way to go, with eSpeak NG being the most capable and flite/SAM being lighter alternatives. And if you're curious where embedded speech synthesis is heading next, keep an eye on TinyTTS and TinyTTSTools, where I'm exploring how far neural TTS can be pushed down onto microcontroller hardware.

All of these projects are open source and available on GitHub under [pschatzmann](https://github.com/pschatzmann) — issues, stars, and contributions are always welcome.
