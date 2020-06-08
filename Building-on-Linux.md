Cool, you're using Linux. Things are easier to configure here. First, install all necessary tools:

### Setting up the Workspace

Install the *latest* version of Cmake:
[https://cmake.org/download/](https://cmake.org/download/)

Now, clone the project:
```sh
git clone https://github.com/luizgabriel/Spatial.Engine.git
cd SpatialEngine
```

Now we need to configure our required dependencies:
```sh
# Install some build dependencies
sudo apt-get install ninja-build build-essentials mesa-common-dev libxi-dev libxxf86vm-dev 

# Install conan
pip install conan 

# Run the project setup script
python ./setup.py
```

### Building (from command line)

```sh
mkdir -p out/build && cd out/build
cmake ../.. -G "CodeBlocks - Unix Makefiles" \
    -DCMAKE_INSTALL_PREFIX=../install \
    -DCMAKE_BUILD_TYPE=Debug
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