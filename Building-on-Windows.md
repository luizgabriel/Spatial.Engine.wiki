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
- [Visual Studio 2017 Community](https://my.visualstudio.com/Downloads?q=visual%20studio%202017%20community)
  > Yes... You'll need both versions of visual studio because the ClangCL toolset is not working yet.
- [LLVM Toolset](https://marketplace.visualstudio.com/items?itemName=LLVMExtensions.llvm-toolchain)
- [VCPKG](https://github.com/microsoft/vcpkg)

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
compiler.toolset=LLVM
compiler.runtime=MTd
compiler.cppstd=17

build_type=Debug

[options]

[build_requires]

[env]
CC=C:/PROGRA~1/LLVM/bin/clang-cl.exe
CXX=C:/PROGRA~1/LLVM/bin/clang-cl.exe
```

The `compiler.toolset=LLVM` is not a valid toolset option. 
To make it valid, we'll need to change the `settings.yml` file inside the `.conan` directory.

```yml
Visual Studio: &visual_studio
    runtime: [MD, MT, MTd, MDd] # <--- Add "MT" and "MTd"
    version: ["8", "9", "10", "11", "12", "14", "15", "16"]
    toolset: [None, v90, v100, v110, v110_xp, v120, v120_xp,
              v140, v140_xp, v140_clang_c2, LLVM-vs2012, LLVM-vs2012_xp,
              LLVM-vs2013, LLVM-vs2013_xp, LLVM-vs2014, LLVM-vs2014_xp,
              LLVM-vs2017, LLVM-vs2017_xp, v141, v141_xp, v141_clang_c2, v142, 
              ClangCl, LLVM] # <--- add this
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
```sh
python ./Scripts/setup_dependencies.py
C:/vcpkg/vcpkg.exe install sdl2
```

### Building (from command line)
```sh
mkdir -p out/build && cd out/build
cmake ../.. -G "Visual Studio 16 2019" -A x64 -T LLVM \
    -DCMAKE_INSTALL_PREFIX=../install \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_TOOLCHAIN_FILE=C://vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build . --target all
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
    "cmake.toolset": "LLVM",
    "cmake.platform": "x64",
    "cmake.generator": "Visual Studio 16 2019",
    "cmake.configureArgs": [
        "-DCMAKE_BUILD_TYPE=Debug",
        "-DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake"
    ],
}
```