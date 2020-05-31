First of all. Make sure your MacBook graphics card supports OpenGL 4.1+. (You'll find [here](https://support.apple.com/pt-br/HT202823))

Now, install all these tools:
```sh
brew update
brew install cmake conan
xcode-select --install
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
cmake ../.. -G "CodeBlocks - Unix Makefiles" \
    -DCMAKE_INSTALL_PREFIX=../install \
    -DCMAKE_BUILD_TYPE=Debug
cmake --build . --target ALL_BUILD
```