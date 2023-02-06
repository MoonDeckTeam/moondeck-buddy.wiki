Also check MoonDeck's [wiki](https://github.com/FrogTheFrog/moondeck/wiki)!

## No audio on fresh stream

Sunshine can sometimes default to using "Steam Streaming Speakers" as the default virtual sink.

When Steam is started and if the audio device is set to "Steam Streaming Speakers", it resets the audio device to the system's default one (for whatever reason). Simply put, you'll have no audio when you start streaming.

The solution is to use a virtual sink other than "Steam Streaming Speakers" in Sunshine. It can be the same sink as your actual audio device if it is turned off during stream or any other virtual sink. For example, [VB-CABLE Virtual Audio Device](https://vb-audio.com/Cable/) works nicely as a virtual sink for Sunshine.

![image](https://user-images.githubusercontent.com/22381748/217065559-395f4f1b-1780-43e8-aefc-cc79ec3ea3bd.png)

## [Linux] Buddy does not detect shader compilation

Vulkan shader compilation puts the detection algorithm into a limbo state, where it is waiting for the game to start, however the Steam does not report the game as running or updating. MoonDeck will timeout after some time saying that the game has failed to start. There is no good solution known at the moment how to detect this that would not give false-positive detection. If this happens to you just start the MoonDeck stream again.

## [Windows] Steam's Big Picture mode is launched, but not the game

The new Big Picture mode has this "Input Tutorial" popup that is shown once when you have a controller plugged in. For this tutorial to be considered done, you needed to just go through it.

In some cases this will prevent Buddy from launching the game, because the tutorial was not done for the `ViGEmBus` controller. If this happens, just guide MoonDeck for the first time be launching the game if it's stuck in the **Home** page.

In some rare cases this tutorial will never show up and will always be considered as incomplete - you won't be able to launch games directly. What causes this is unknown, but clearing the Steam's user data or reinstalling the Steam seems to help - tutorial will be shown next time.

To check if this case applies to you, close Steam and run the following in a terminal or Windows' Run window (Win+R):

`"<path_to_steam_exe>" -bigpicture -applaunch <some_app_id>`

If this works, then you have a working command line. Now close Steam and run the same command while you are streaming **Desktop** directly via Moonlight. If the game does not launch (only **Home** page is shown), you are affected by this issue.

## [Windows] Controller input is not working

This is a Sunshine or Moonlight issue. If migrating from Sunshine version <0.17, they recommend to do a complete reinstall. Otherwise try reinstalling `ViGEmBus` or asking on their Discord for support.

## Failed to find application MoonDeckStream

Make sure the [Sunshine setup](https://github.com/FrogTheFrog/moondeck-buddy/wiki/Sunshine-setup) step has been completed.

In some rare cases the app list is not synced between Sunshine and Moonlight. Manually verify that MoonDeckStream is in the app list, otherwise forget the host and add it again.

If you have multiple host sharing very similar name where only difference is lower-case and upper-case letters, Moonlight might also select an incorrect one to start the stream with.