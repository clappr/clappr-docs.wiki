# Introduction
Clappr is an open-source extensible media player.

This architecture is currently implemented on multiple platforms: [Android](https://github.com/clappr/clappr-android), [Web (partial implementation)](https://github.com/clappr/clappr) and [iOS (partial implementation)](https://github.com/clappr/clappr-ios).

Clappr main classes:

[[/main_classes.png]]

* __Player__ : Main external interface.
* __Core__ : Keep the global state and the main display area.
* __Container__ : Handle a display area where a media can be played.
* __Playback__ : The actual media playback (HLS, DASH, ...)
