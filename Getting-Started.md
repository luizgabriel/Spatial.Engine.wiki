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

## File System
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

## The window
The application will configure the necessary context for the creation of a window where we will start the graphics systems.
```
auto window = app.getWindowContext().createWindow(1280, 720, "Spatial Engine");
```
In this line, we created a 1280 x 720 *pixels* window with `Spatial Engine` as the title. The `window` object is only temporary, because it must belong to the Rendering System.

## The Rendering System
He who takes care of the graphics update routine (the graphic pipeline). For this, the system needs to have control over the object lifetime of the window, so we give it control with `std::move(window)`
```cpp
auto rendering = RenderingSystem{std::move(window)};
```
The rendering system uses the [google/filament](https://github.com/google/filament) library internally, so you will see several calls to the library's namespace in the following explanations.

## O Sistema de Input Padrão
```cpp
auto input = InputSystem{};
```
O sistema de *input* (entrada) padrão, é responsável por atualizar o estado global dos componentes de entrada. Enquanto esse sistema funciona. Quando precisamos saber se um input foi pressionado só precisamos digitar:
```cpp
if (Input::released(Key::G))
   myFlag = !myFlag;
```
###### Veja [Spatial.Sandbox/src/SandboxInterface.cpp#L100](https://github.com/luizgabriel/Spatial.Engine/blob/b05a07a95308b8663a2370e4b4b71f27f9f893c3/Spatial.Sandbox/src/SandboxInterface.cpp#L100)

> OBS.: Até agora vimos só dois estados globais na aplicação. O `Asset` (onde informamos o diretório absoluto dos recursos) e o `Input` (Onde checamos entradas de teclado e mouse). Por enquanto, só existem esses dois objetos globais em todo o sistema da engine, por decisões de arquitetura do projeto. Não é muito saudável encher projetos com singletons e variaveis globais, então nos restringimos a apenas esses dois.

## Sistema de Interface do Usuário
```
auto ui = UserInterfaceSystem{rendering, path{"fonts"} / "Roboto-Medium.ttf"};
```
Este sistema é responsável configurar o [ocornut/imgui](https://github.com/ocornut/imgui). Uma biblioteca interessante que usamos para renderizar facilmente interfaces gráficas sem usar os componentes do sistema operacional. Ele depende diretamente do Sistema de Renderização, por isso, existe essa dependência explícita no construtor do objeto. Além disso, no construtor informamos que a fonte padrão fica em `fonts/Roboto-Medium.ttf`. Este caminho é relativo ao que informamos no sistema de arquivos como a pasta de recursos.

## Sistemas do Usuário
Bom, esses são os sistemas principais da engine. Entretanto, você não precisa ficar preso a eles. Pode muito bem substituí-los e/ou adicionar os seus próprios. No códigos, criamos um sistema simples onde embarcamos o código de aplicação de visualização. Nela podemos ver um simples modelo tridimensional com textura e material.
```
auto sandbox = Sandbox{rendering};
```

Explicamos como criar sistemas posteriormente. Agora, vamos nos concentrar nesta linha:
```
connect(app, &rendering, &input, &ui, &sandbox);
```
É aqui que a mágica acontece. A aplicação conta com um sistema de fila de eventos implementada usando a [skypjack/entt](https://github.com/skypjack/entt). Esta função `connect` usa as propriedades mágicas da metaprogramação para conectar a rotina da aplicação aos subsistemas.


