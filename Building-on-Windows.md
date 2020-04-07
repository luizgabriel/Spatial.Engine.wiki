The Windows OS doesn't like to help C++ developers. The process is easier when building on MacOS or Linux, but if you're still using Windows, you'll have to pay the price. The major problem is that the filament engine requires to be build with the LLVM Clang compiler, so we cannot simply use GCC with MinGW or Visual Studio with all default configurations. So we'll have to install some heavy tools in your computer and tweak some configuration options to make it work.

First of all. Make sure your graphics card supports OpenGL 4.1+. If not, buy another one.
Now, install all these tools:
- [CMake](https://cmake.org/download/)
- [Conan](https://conan.io/downloads.html)
- [Visual Studio 2019 Community](https://visualstudio.microsoft.com/pt-br/downloads/)
  > Enable these options:
  > - MSVC v140
### Configuring Conan

The SDL2 only builds with v140 toolset, so update your conan profile with:
```
[settings]
os=Windows
os_build=Windows
arch=x86_64
arch_build=x86_64

compiler=Visual Studio
compiler.version=16
compiler.runtime=MTd

sdl2:compiler=Visual Studio
sdl2:compiler.version=16
sdl2:compiler.toolset=v140
sdl2:compiler.runtime=MTd
```

### Setting up the Workspace
First clone the project:
```sh
git clone https://github.com/luizgabriel/Spatial.Engine.git SpatialEngine
cd SpatialEngine
```
Now run the setup script:
```sh
python ./Scripts/SetupDependencies.py
```

### Building (from command line)
```sh
mkdir -p out/build && cd out/build
cmake ../.. -G "Visual Studio 16 2019" -A x64 \
    -DCMAKE_INSTALL_PREFIX=../install \
    -DCMAKE_BUILD_TYPE=Debug
cmake --build . --target ALL_BUILD
```

### Building (with Visual Studio Code)

- [Visual Studio Code](https://code.visualstudio.com/)
  > - Install the [C++ Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
  > - Install the [CMake Extension](https://marketplace.visualstudio.com/items?itemName=twxs.cmake)
  > - Install the [CMake Tools Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)

We're not using Visual Studio as an IDE (just as build tool) because its cmake integration is still buggy when working with LLVM toolset, so you'll need to use Visual Studio Code as your IDE for debugging and building the Spatial Engine. If you installed all required extensions, you'll just need to set some cmake configuration options.

`.vscode/settings.json`
```json
{
    "cmake.buildDirectory": "${workspaceFolder}/out/build",
    "cmake.installPrefix": "${workspaceFolder}/out/install",
    "cmake.generator": "Visual Studio 16 2019",
    "cmake.platform": "x64",
    "cmake.configureArgs": [
        "-DCMAKE_BUILD_TYPE=Debug"
    ]
}
```