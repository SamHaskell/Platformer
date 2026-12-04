<!-- [![header][header-url]][header-link] -->

# Untitled Platformer

> This was a work-in-progress 2D Platformer, built using SFML & DearImGui in C++.

This was really just an exploration into giving SFML a try to do something simple from-scratch

I've had a great time putting this together over the past couple of weeks, and I'm really looking forward to taking this project wherever it might go. For now I'm focused on getting something playable together, a main menu and some demo levels, before deciding on any further direction to head in.

![A screenshot of the game, with debug overlay shown](./res/game.png)

You can check out a demo showcasing the current status of the project by clicking the image below!

[![A video showing some of the engine functionality of the game](https://img.youtube.com/vi/P-MXMrSFqmk/0.jpg)](https://www.youtube.com/watch?v=P-MXMrSFqmk)

## Features

* Engine
  * Component based architecture (not pure ECS, but I am currently looking to switch to a more data-oriented backend)
  * Scene switching and deserialisation from custom level json specification
  * Asset loading at startup from configurable asset manifest

* Gameplay
  * Satisfying and responsive character controller
  * Animated sprite and animation state switching
  * Swept AABB (interpolated) collision detection
  * Box-based camera system with damped player tracking

* Tooling
  * Debug overlay for easy debugging of game during runtime
  * Early exploration for a level editor, potentially bundled in with main game executable

## Installation

As of right now, this project only builds on MacOS. To get started just clone the repo and run premake5 gmake on the root directory.

I am not aware of any easy/reliable way to compile SFML based games for WASM so unfortunately I can't provide a web build. In the future I may decide to rip out the SFML stuff and roll my own batched OpenGL renderer, so WASM could be an option then.

## Built With

* [SFML](https://www.sfml-dev.org/) - Simple & Fast Multimedia Library
* [DearIMGUI](https://github.com/ocornut/imgui) - Immediate-Mode GUI
