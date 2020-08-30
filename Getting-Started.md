Now, let's dive into the usage details of the Spatial Engine.

The project is separated in two main folders:
```
Spatial.Engine
│   README.md
└── Spatial.Core (Contains everything the engine offers for you)
└── Spatial.Editor (The engine scene editor built with all the Core tools)
└── Spatial.Res (A C++ code generator for embedding resource files inside the Spatial.Editor binary)
```

You can take a look at the `Spatial.Core` folder to understand how the darker details have been implemented. But for now we will understand how `Spatial.Editor` makes use of the engine's features.

If you open the file `Spatial.Editor\src\main.cpp`, you will see the starting point of the executable.
```cpp
int main(int argc, char* argv[])
{
	Asset::init(path{argv[0]}.parent_path() / "assets");
	const auto config = readConfigFile("config/application.toml");

	return setup(config, [](auto& app, auto& services) {
		auto sandbox = System<Sandbox>{app, services.rendering};
		return app.run();
	});
}
```
###### See also [Spatial.Sandbox/src/main.cpp#L13](https://github.com/luizgabriel/Spatial.Engine/blob/master/Spatial.Sandbox/src/main.cpp#L13)

## The File System
Well, let's understand step by step how it all happens.
First, we inform the directory system where our assets are:
```cpp
Asset::init(path{argv[0]}.parent_path() / "assets");
```
This way, whenever we read a file, it will be relative to that directory. In this case, when the project is compiled it goes to a folder called `assets/` next to the executable folder. This should be the first command to execute to ensure that all necessary files are read correctly.

## Reading Configuration Files
You can read configuration files with the readConfigFile() function. We use this file to define the window properties and ui options.
```cpp
const auto config = readConfigFile("config/application.toml");
```

## The User-Defined Systems
You can add, replace or remove subsystems.  The `Sandbox` class is an example of an user-defined subsystem.
```cpp
auto sandbox = System<Sandbox>{app, rendering};
```

## The System\<T\> pattern
This template class encapsulates the connect/disconnect logic of any T object with the Application routine in a RAII style. Without it, you'd have to be explicit:
```cpp
auto sandbox = Sandbox{rendering};
connect(app, sandbox);

// Goes out of scope
disconnect(app, sandbox);
```

## The setup function.

If you don't want to modify or overwrite the default subsystems of the engine, the setup function is the fastest way to configure all basic subsystems. It initializes the Rendering System, the Input System, the User Interface System and creates the main window. You can access a reference to all these subsystems with the `services` variable.
```cpp
setup(config, [](auto& app, auto& services) {
	//
	// Your subsystems
	//

	// Starts the main loop
	return app.run();
});
```