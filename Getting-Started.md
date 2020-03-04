Now, lets' dive into the usage details of the Spatial Engine.

The project is separated in two main folders:
```
Spatial.Engine
│   README.md
└── Spatial.Core (Contains everything the engine offers for you)
└── Spatial.Sandbox (A sandbox for you to play with the engine)
```

You can take a look at the `Spatial.Core` folder to understand how the darker details have been implemented. But for now we will understand how `Spatial.Sandbox` makes use of the engine's features.

If you open the file `Spatial.Sandbox\src\main.cpp`, you will see the starting point of the executable.
```cpp
int main(int arc, char *argv[])
{
    auto binaryPath = path{argv[0]}.parent_path();
    Asset::init(binaryPath.parent_path() / "assets");

    auto app = Application{};
    auto window = app.getWindowContext().createWindow(1280, 720, "Spatial Engine");
    auto rendering = RenderingSystem{std::move(window)};
    auto input = InputSystem{};
    auto ui = UserInterfaceSystem{rendering, path{"fonts"} / "Roboto-Medium.ttf"};
    auto sandbox = Sandbox{rendering};

    connect(app, &rendering, &input, &ui, &sandbox);

    return app.run();
}
```
###### See also [Spatial.Sandbox/src/main.cpp#L21](https://github.com/luizgabriel/Spatial.Engine/blob/b05a07a95308b8663a2370e4b4b71f27f9f893c3/Spatial.Sandbox/src/main.cpp#L21)

## The File System
Well, let's understand step by step how it all happens.
First, we inform the directory system where our assets are:
```cpp
 auto binaryPath = path{argv[0]}.parent_path();
 Asset::init(binaryPath.parent_path() / "assets");
```
This way, whenever we read a file, it will be relative to that directory. In this case, when the project is compiled it goes to a folder called `assets/` next to the executable folder. This should be the first command to execute to ensure that all necessary files are read correctly.

## The Application System
```cpp
auto app = Application{};
```
In this line we start the application. Here nothing special happens yet, because an application is a cart without wheels until we connect its subsystems to it. The application's function is to organize the main loop.

## The Main Window
The application will configure the necessary context for the creation of a window where we will start the graphics systems.
```cpp
auto window = app.getWindowContext().createWindow(1280, 720, "Spatial Engine");
```
In this line, we created a 1280 x 720 *pixels* window with `Spatial Engine` as the title. The `window` object is only temporary, because it must belong to the Rendering System.

## The Rendering System
He who takes care of the graphics update routine (the graphic pipeline). For this, the system needs to have control over the object lifetime of the window, so we give it control with `std::move(window)`
```cpp
auto rendering = RenderingSystem{std::move(window)};
```
The rendering system uses the [google/filament](https://github.com/google/filament) library internally, so you will see several calls to the library's namespace in the following explanations.

##  The Default Input System
```cpp
auto input = InputSystem{};
```
The standard *input* system is responsible for updating the global state of the input components. While this system works. When we need to know if an input was pressed, we just need to type:
```cpp
if (Input::released(Key::G))
   myFlag = !myFlag;
```
###### See also [Spatial.Sandbox/src/SandboxInterface.cpp#L100](https://github.com/luizgabriel/Spatial.Engine/blob/b05a07a95308b8663a2370e4b4b71f27f9f893c3/Spatial.Sandbox/src/SandboxInterface.cpp#L100)

> NOTE: So far we have only seen two global states in the application. `Asset` (where we inform the absolute resource directory) and` Input` (Where we check keyboard and mouse inputs). For now, there are only these two global objects in the entire engine system, due to design architecture decisions. It is not very healthy to fill projects with singletons and global variables, so we restrict ourselves to just those two.

## The User Interface System
```cpp
auto ui = UserInterfaceSystem{rendering, path{"fonts"} / "Roboto-Medium.ttf"};
```
This system is responsible for configuring [ocornut/imgui](https://github.com/ocornut/imgui). An interesting library that we use to easily render graphical interfaces without using the components of the operating system. It depends directly on the Rendering System, so there is this explicit dependency on the object's constructor. In addition, in the constructor we inform that the default font is in `fonts/Roboto-Medium.ttf`. This path is relative to what is reported in the file system as the resource folder.

## The User Systems
Bom, esses são os sistemas principais da engine. Entretanto, você não precisa ficar preso a eles. Pode muito bem substituí-los e/ou adicionar os seus próprios. No códigos, criamos um sistema simples onde embarcamos o código de aplicação de visualização. Nela podemos ver um simples modelo tridimensional com textura e material.
```
auto sandbox = Sandbox{rendering};
```

We explain how to create systems later. Now, let's focus on this line:
```
connect(app, &rendering, &input, &ui, &sandbox);
```
This is where the magic happens. The application has an event queuing system implemented using [skypjack/entt](https://github.com/skypjack/entt). This `connect()` function uses the magical properties of metaprogramming to connect the application routine to the subsystems.


