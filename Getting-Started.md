Now, lets' dive into the usage details of the Spatial Engine.

The project is separated in two main folders:
```
Spatial.Engine
│   README.md
└── Spatial.Core (Contém tudo que a engine oferece para você)
└── Spatial.Sandbox (Uma caixinha de areia para você brincar com a engine)
```

Você pode dar uma olhada na pasta `Spatial.Core` para entender como foram implementados os detalhes mais sombrios. Mas por enquanto vamos entender como o `Spatial.Sandbox` faz uso das funcionalidades da engine.

Se você abrir o arquivo `Spatial.Sandbox\src\main.cpp`, verá o ponto de partida do executável.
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
###### Veja [Spatial.Sandbox/src/main.cpp#L21](https://github.com/luizgabriel/Spatial.Engine/blob/b05a07a95308b8663a2370e4b4b71f27f9f893c3/Spatial.Sandbox/src/main.cpp#L21)

## Sistema de Arquivos
Bom, vamos entender passo a passo como tudo acontece.
Primeiro, informamos para o sistema de diretórios onde estão os nossos recursos (assets):
```cpp
 auto binaryPath = path{argv[0]}.parent_path();
 Asset::init(binaryPath.parent_path() / "assets");
```
Desta forma, toda vez que lermos um arquivo, ele estará relativo a este diretório. No caso, quando o projeto é compilado ele vai para uma pasta chamado `assets/` ao lado da pasta do executável. Este deve ser o primeiro comando a executar para garantir que todos os arquivos necessários serão lidos corretamente.

## O Sistema da Aplicação
```cpp
auto app = Application{};
```
Nesta linha inicializamos a aplicação. Aqui não acontece nada de especial ainda, porque uma aplicação é um carrinho sem rodas enquanto não conectamos seus subsistemas a ele. A função da aplicação é organizar o loop principal.

## A Janela
A aplicação irá configurar o contexto necessário para a criação de uma janela onde inicializaremos os sistemas gráficos.
```
auto window = app.getWindowContext().createWindow(1280, 720, "Spatial Engine");
```
Nesta linha, criamos uma janela de 1280 x 720 *pixels* com `Spatial Engine` como título. O objeto `window` é só temporário, porque ele deve pertencer ao Sistema de Renderização.

## O Sistema de Renderização
Ele que toma conta de rotina de atualização dos gráficos (o pipeline gráfico). Para isso, o sistema precisa ter controle sobre o *lifetime* da janela, então nós damos o controle a ele com o `std::move(window)`
```cpp
auto rendering = RenderingSystem{std::move(window)};
```
O sistema de renderização usa a biblioteca [google/filament](https://github.com/google/filament) internamente, então você verá várias chamadas ao *namespace* da biblioteca nas próximas explicações.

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


