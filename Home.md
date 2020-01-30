## 1. Welcome to the **Spatial Engine** wiki!

In this guide, I'll walk you through all details of this engine.
The Spatial Engine is an Open-source project started by [Gabriel Lacerda](https://github.com/luizgabriel).
Maybe you're asking yourself: *"Wait a minute. Why do we need another game engine?"* - and you're right. There are plenty of well known game engines like Unity, Unreal Engine, some open-source like Panda 3D, Xenko and Lumberyard Engine, etc.
I have no arguments to convince you that building another engine is a good idea. It's like creating a new javascript library. There are tons of then, some already do the job. Later on another library appears and the community starts to embrace the idea and suddenly both libraries are so powerful that they divide opinions among developers about which one is better at something. 

Building a game engine is hard and the necessary skill are completely different from creating a game.
The Spatial Engine stills pretty simple and also really far from complete. But if its a good idea, the community will embrace it.

## 2. External dependencies
We all know that most of C++ projects try to avoid external dependencies due to the exponential increase of complexity added to the build configuration step. Although, it was necessary to not start from completely scratch, because that are plenty of very good libraries out there and we're not here to reinvent the wheel, just to improve it. 

### 2.1 Necessary tools
So, to be able to simplify the process when we're integrating a new external library, I chose to use [Conan](https://conan.io) as our main package management tool. And for simplifying the build and configuration step I chose [CMake](https://cmake.org).

### 2.2 Rendering Engine
Some game engines implement their own rendering library, but as I said, there are very powerful, well-tested and open-source solutions out there. I chose google's [filament](https://github.com/google/filament) rendering engine. You can click and see for yourself all their documentation. They did a pretty good job [documentation](https://google.github.io/filament/Filament.html) and I recommend you to read it all as a homework.

### 2.3 Other external libraries
The other external libraries are described in the [`conanfile.txt`](https://github.com/luizgabriel/Spatial.Engine/blob/master/conanfile.txt).

### 2.4 Backend
The supported backends are the same that the filament engine supports, so I'll just copy and paste then here:
- **OpenGL 4.1+ for Linux, macOS and Windows**
- OpenGL ES 3.0+ for Android and iOS
- Metal for macOS and iOS
- Vulkan 1.0 for Android, Linux, macOS, and Windows
- WebGL 2.0 for all platforms

The only platform that I succeeded testing was the desktop one (Mac and Windows) with OpenGL 4.1+. So feel free to try to compile the engine to other supported ones.