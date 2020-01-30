## 3. Building (Windows)

The Windows OS doesn't like to help C++ developers. The process is easier when building on MacOS or Linux, but if you're still using Windows, you'll have to pay the price. The major problem is that the filament engine requires to be build with the LLVM Clang compiler, so we cannot simply use GCC with MinGW or Visual Studio with all default configurations. So we'll have to install some heavy tools in your computer and tweak some configuration options to make it work.

First of all. Make sure your graphics card supports OpenGL 4.1+. If not, buy another one.
Now, install all these tools:
- [CMake](https://cmake.org/download/)
- [Conan](https://conan.io/downloads.html)
- [LLVM](https://github.com/llvm/llvm-project/releases/)
  > Scroll down until you see LLVM-9.0.***-win64.exe**
- [Visual Studio 2019 Community](https://visualstudio.microsoft.com/pt-br/downloads/)
  > Make sure to make these options:
  >
  > ![LLVM Option](https://devblogs.microsoft.com/cppblog/wp-content/uploads/sites/9/2019/04/Clang-Compilers-for-Windows-Installer-Annotated.png)
- [Visual Studio 2017 Community](https://my.visualstudio.com/Downloads?q=Visual%20Studio%20Community%202017)
  > Yes, you'll need both 2019 and 2017 version to make it work. (Weird window's things)
  > - Install this [LLVM Toolchain extension](https://marketplace.visualstudio.com/items?itemName=LLVMExtensions.llvm-toolchain)
- [Visual Studio Code](https://code.visualstudio.com/)
  > - Install the [C++ Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
  > - Install the [CMake Extension](https://marketplace.visualstudio.com/items?itemName=twxs.cmake)
  > - Install the [CMake Tools Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
- [VCPKG](https://github.com/microsoft/vcpkg)

### 3.1 Configuring Conan

By default, Conan will look for a MinGW installation looking for GCC, and that's not what we want. So we'll need to creating a new conan profile defining all the configuration we want. So, find the profiles folder in `C:\\Users\YOUR_USER\.conan\profiles` and create a file called `clang` (without extension) and put this:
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
```

The `compiler.toolset=LLVM` is not a valid toolset option. To make it valid, we'll need to change the `settings.yml` file inside the `.conan` directory.

![.conan\settings.yml](https://i.imgur.com/Spttram.png)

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
Say `yes` when it asks you about the VCPKG and paste the executable file: `C:\vcpkg\vcpkg.exe`

### 3.3 Visual Studio Code
We're not using Visual Studio as an IDE (just as build tool) because its cmake integration is still buggy when working with LLVM toolset, so you'll need to use Visual Studio Code as your IDE for debugging and building the Spatial Engine.
If you installed all required extensions, you'll just need to set some cmake configuration options.

With the Visual Studio Code open in the `SpatialEngine` folder, press `CTRL + SHIFT + P`, type `Open Settings (UI)`
 and select the first option.

Change to `Workspace` settings and on the `Search Settings` text input type `cmake` and then set these options:

![build directory](https://i.imgur.com/HUNRAeF.png)
![configure variables](https://i.imgur.com/kX7KRql.png)
![generator](https://i.imgur.com/MdvMa0d.png)
![platform](https://i.imgur.com/2QckZvG.png)
![toolset](https://i.imgur.com/MuaWWJu.png)

These options will tell visual studio to configure cmake just like this:
```sh
mkdir -p out/build
cd out/build
cmake ../.. -G "Visual Studio 16 2019" -A x64 -T LLVM \
      -DCMAKE_BUILD_TYPE=Debug \
      -DCMAKE_TOOLCHAIN_FILE="C:/vcpkg/scripts/buildsystems/vcpkg.cmake"
cmake --build . --config Debug --target Spatial.Sandbox
```
Its too much to remember, so we may stick with the 21 century option with the nice UI abstraction.

Just press `CTRL + SHIFT + P` and select `Cmake: Configure`. The first time you run the configure step will take some time, but if you configure everything properly, it will work. Now, `F5` key or `CTRL + SHIFT + P` with `Cmake: Build` and the build process will start. The first time always take ages, because conan will start building all external dependencies before proceed to build the actual engine.