Cool, you're using Linux. Things are easier to configure here. First, install all necessary tools:

### Setting up the Workspace

Install the latest version of Cmake (version 3.15 is the current required minimum):
[https://cmake.org/download/](https://cmake.org/download/)

Now, clone the project:
```sh
git clone https://github.com/luizgabriel/Spatial.Engine.git
cd SpatialEngine
```

Now we need to configure our required dependencies
```sh
python3 ./Scripts/setup_dependencies.py
sudo apt-get install clang-9 libc++abi-dev ninja-build libsdl2-dev libxi-dev mesa-common-dev libgl1-mesa-dev
```

(Optionally) Configure Clang 9 as your default `C++` compiler:
```sh
update-alternatives --install /usr/bin/clang clang /usr/bin/clang-7 100
update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-7 100
update-alternatives --install /usr/bin/cc cc /usr/bin/clang 100
update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang++ 100
```

Create a Clang profile on conan:

`~\.conan\profiles\clang`
```
[settings]
os=Linux
os_build=Linux
arch=x86_64
arch_build=x86_64
compiler=clang
compiler.version=9
compiler.cppstd=17
compiler.libcxx=libstdc++11
build_type=Debug  
[options]
[build_requires]
[env]
CONAN_CMAKE_GENERATOR=Ninja
```

### Building (from command line)

```
mkdir -p out/build
cd out/build
cmake ../.. -G "Ninja" -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=../install/
cmake --build . --target all
```

### Building (with Visual Studio Code)

Finally, open [Visual Studio Code](https://code.visualstudio.com/).
Install these extensions:
  - Install the [C++ Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
  - Install the [CMake Extension](https://marketplace.visualstudio.com/items?itemName=twxs.cmake)
  - Install the [CMake Tools Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)

Create a workspace settings inside the project folder:

`.vscode/settings.yml`
```json
{
    "cmake.generator": "Ninja",
    "cmake.buildDirectory": "${workspaceFolder}/out/build",
    "cmake.installPrefix": "${workspaceFolder}/out/install"
}
```

Now, press `Ctrl + Shift + P` and type `CMake: Configure` then `CMake: Build`