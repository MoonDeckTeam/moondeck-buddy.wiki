Also check MoonDeck's [wiki](https://github.com/FrogTheFrog/moondeck/wiki)!

# No audio on fresh stream

Sunshine can sometimes default to using "Steam Streaming Speakers" as the default virtual sink.

When Steam is started and if the audio device is set to "Steam Streaming Speakers", it resets the audio device to the system's default one (for whatever reason). Simply put, you'll have no audio when you start streaming.

The solution is to use a virtual sink other than "Steam Streaming Speakers" in Sunshine. It can be the same sink as your actual audio device if it is turned off during stream or any other virtual sink. For example, [VB-CABLE Virtual Audio Device](https://vb-audio.com/Cable/) works nicely as a virtual sink for Sunshine.

![image](https://user-images.githubusercontent.com/22381748/217065559-395f4f1b-1780-43e8-aefc-cc79ec3ea3bd.png)
