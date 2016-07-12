# Introduction
Clappr is an open source, event based, plugin oriented extensible media player.

This architecture is currently implemented on multiple platforms: [Android](https://github.com/clappr/clappr-android), [Web (partial implementation)](https://github.com/clappr/clappr) and [iOS (partial implementation)](https://github.com/clappr/clappr-ios).

[[/main_classes_picture.png]]

Clappr main components are:

* __Player__ : Main external interface.
* __Core__ : Manage the Clappr global state, including other components lifecycle. Is also responsible for the main display area.
* __Container__ : Handle a display area where a media can be played.
* __Playback__ : The actual media playback.

[[/main_classes_diagram.png]]

We favor event based components communication, both internally as well as for external interface. Thus all Clappr classes shall be derived from the BaseObject classes:

[[/base_classes.png]]

Clappr is plugin oriented:

[[/plugin_classes.png]]

Follows the main components relation with base classes:

[[/classes_full.png]]
