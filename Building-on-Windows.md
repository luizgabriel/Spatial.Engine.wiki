The Windows OS doesn't like to help C++ developers. The process is easier when building on MacOS or Linux, but if you're still using Windows, you'll have to pay the price. The major problem is that the filament engine requires to be build with the LLVM Clang compiler, so we cannot simply use GCC with MinGW or Visual Studio with all default configurations. So we'll have to install some heavy tools in your computer and tweak some configuration options to make it work.

First of all. Make sure your graphics card supports OpenGL 4.1+. If not, buy another one.
Now, install all these tools:
- [CMake](https://cmake.org/download/)
- [Conan](https://conan.io/downloads.html)
- [LLVM](https://github.com/llvm/llvm-project/releases/)
  > Scroll down until you see LLVM-10.0.***-win64.exe**
- [Visual Studio 2019 Community](https://visualstudio.microsoft.com/pt-br/downloads/)
  > Enable these options:
  > - Clang Compiler for Windows
  > - MSVC v140
### Configuring Conan

By default, Conan will look for a MinGW installation looking for GCC, and that's not what we want. So we'll need to creating a new conan profile defining all the configuration we want. So, find the profiles folder in `C:\\Users\%USERNAME%\.conan\profiles` and create a file called `clang` (without extension) and put this:
```
[settings]
os=Windows
os_build=Windows
arch=x86_64
arch_build=x86_64

compiler=Visual Studio
compiler.version=16
compiler.runtime=MTd

filament:compiler=Visual Studio
filament:compiler.version=16
filament:compiler.toolset=ClangCl
filament:compiler.runtime=MTd

sdl2:compiler=Visual Studio
sdl2:compiler.version=16
sdl2:compiler.toolset=v140
sdl2:compiler.runtime=MTd

build_type=Debug

[options]

[build_requires]

[env]
```

The `compiler.toolset=ClangCl` is not a valid toolset option. 
To make it valid, we'll need to change the `settings.yml` file inside the `.conan` directory.

```yml
Visual Studio: &visual_studio
    runtime: [MD, MT, MTd, MDd]
    version: ["8", "9", "10", "11", "12", "14", "15", "16"]
    toolset: [None, v90, v100, v110, v110_xp, v120, v120_xp,
              v140, v140_xp, v140_clang_c2, LLVM-vs2012, LLVM-vs2012_xp,
              LLVM-vs2013, LLVM-vs2013_xp, LLVM-vs2014, LLVM-vs2014_xp,
              LLVM-vs2017, LLVM-vs2017_xp, v141, v141_xp, v141_clang_c2, v142,
              ClangCl] # <--- add this
    cppstd: [None, 14, 17, 20]
```
Make sure you have added the highlighted parts.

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
cmake ../.. -G "Visual Studio 16 2019" -A x64 -T ClangCl \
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
    "cmake.toolset": "ClangCl",
    "cmake.platform": "x64",
    "cmake.configureArgs": [
        "-DCMAKE_BUILD_TYPE=Debug",
        "-DCMAKE_CXX_COMPILER:FILEPATH=C://PROGRA~1/LLVM/bin/clang-cl.exe",
        "-DCMAKE_C_COMPILER:FILEPATH=C://PROGRA~1/LLVM/bin/clang-cl.exe"
    ]
}
```