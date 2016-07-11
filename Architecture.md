# Introduction
Clappr is an open-source extensible media player.

This architecture is currently implemented on multiple platforms: [Android](https://github.com/clappr/clappr-android), [Web (partial implementation)](https://github.com/clappr/clappr) and [iOS (partial implementation)](https://github.com/clappr/clappr-ios).

Clappr main classes:

[[/main_classes.png]]

* ** Player ** : Main external interface.
* ** Core ** : Keep the global state and the main display area.
* ** Container ** : Handle a display area where a media can be played.
* ** Playback ** : The actual media playback (HLS, DASH, ...)
