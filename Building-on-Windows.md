## 3. Building (Windows)

The Windows OS doesn't like to help C++ developers. The process is easier when building on MacOS or Linux, but if you're still using Windows, you'll have to pay the price. The major problem is that the filament engine requires to be build with the LLVM Clang compiler, so we cannot simply use GCC with MinGW or Visual Studio with all default configurations. So we'll have to install some heavy tools in your computer and tweak some configuration options to make it work.

First of all. Make sure your graphics card supports OpenGL 4.1+. If not, buy another one.
Now, install all these tools:
- [CMake](https://cmake.org/download/)
- [Conan](https://conan.io/downloads.html)
- [LLVM](https://github.com/llvm/llvm-project/releases/)
  > Scroll down until you see LLVM-9.0.***-win64.exe**
- [Visual Studio 2019 Community](https://visualstudio.microsoft.com/pt-br/downloads/)
  > Make sure to mark these options:
  >
  > ![LLVM Option](https://devblogs.microsoft.com/cppblog/wp-content/uploads/sites/9/2019/04/Clang-Compilers-for-Windows-Installer-Annotated.png)
- [Visual Studio 2017 Community](https://visualstudio.microsoft.com/pt-br/downloads/)
  > Make sure to mark these options:
  >
  > ![LLVM Option](https://devblogs.microsoft.com/cppblog/wp-content/uploads/sites/9/2019/04/Clang-Compilers-for-Windows-Installer-Annotated.png)

### 3.1 Configuring Conan

By default, Conan will look for a MinGW installation looking for GCC, and that's not what we want. So we'll need to creating a new conan profile defining all the configuration we want. So, find the profiles folder in `C:\\Users\%USERNAME%\.conan\profiles` and create a file called `clang` (without extension) and put this:
```
[settings]
os=Windows
os_build=Windows
arch=x86_64
arch_build=x86_64

compiler=Visual Studio
compiler.version=16
compiler.toolset=ClangCl
compiler.runtime=MTd
compiler.cppstd=17

build_type=Release

[options]

[build_requires]

[env]
CC=C:/PROGRA~1/LLVM/bin/clang-cl.exe
CXX=C:/PROGRA~1/LLVM/bin/clang-cl.exe
```

The `compiler.toolset=ClangCl` is not a valid toolset option. 
To make it valid, we'll need to change the `settings.yml` file inside the `.conan` directory.

```yml
Visual Studio: &visual_studio
    runtime: [MD, MT, MTd, MDd] # <--- Add "MT" and "MTd"
    version: ["8", "9", "10", "11", "12", "14", "15", "16"]
    toolset: [None, v90, v100, v110, v110_xp, v120, v120_xp,
              v140, v140_xp, v140_clang_c2, LLVM-vs2012, LLVM-vs2012_xp,
              LLVM-vs2013, LLVM-vs2013_xp, LLVM-vs2014, LLVM-vs2014_xp,
              LLVM-vs2017, LLVM-vs2017_xp, v141, v141_xp, v141_clang_c2, v142, 
              ClangCl] # <--- add this
    cppstd: [None, 14, 17, 20]
```
Make sure you have added the highlighted parts.

### 3.2 Setting up the Workspace
First clone the project:
```sh
git clone https://github.com/luizgabriel/Spatial.Engine.git SpatialEngine
cd SpatialEngine
```
Now run the setup script:
```
./Scripts/SetupDependencies.sh
```

### 3.3 Visual Studio 2019
Create a file `CMakeSettings.json` inside the project directory.
```json
{
  "configurations": [
    {
      "name": "x64-Clang-Debug",
      "generator": "Visual Studio 16 2019 Win64",
      "configurationType": "Debug",
      "buildRoot": "${projectDir}\\out\\build\\${name}",
      "installRoot": "${projectDir}\\out\\install\\${name}",
      "cmakeExecutable": "C:/Program Files/CMake/bin/cmake.exe",
      "cmakeCommandArgs": "-T LLVM",
      "buildCommandArgs": "\\v:minimal",
      "ctestCommandArgs": "",
      "inheritEnvironments": [],
      "intelliSenseMode": "windows-clang-x64",
      "variables": [
        {
          "name": "CMAKE_CXX_COMPILER",
          "value": "C:/Program Files/LLVM/bin/clang-cl.exe",
          "type": "FILEPATH"
        },
        {
          "name": "CMAKE_C_COMPILER",
          "value": "C:/Program Files/LLVM/bin/clang-cl.exe",
          "type": "FILEPATH"
        }
      ]
    }
  ]
}
```
Make sure these added paths make sense in your computer.

All these options will hint Visual Studio to build the project with MSVC-like Clang, like if we're building in command line with:

```sh
mkdir -p out/build/x64-Clang-Debug
cd out/build/x64-Clang-Debug
cmake ../../../ -G "Visual Studio 16 2019" -A x64  -T "LLVM"
  \ -DCMAKE_CXX_COMPILER:FILEPATH="C:/Program Files/LLVM/bin/clang-cl.exe"
  \ -DCMAKE_C_COMPILER:FILEPATH="C:/Program Files/LLVM/bin/clang-cl.exe"
  \ -DCMAKE_CONFIGURATION_TYPES="Debug"
cmake --build . --config Debug --target Spatial.Sandbox
```
Its too much to remember, so we may stick with the 21 century option with the nice UI abstraction.