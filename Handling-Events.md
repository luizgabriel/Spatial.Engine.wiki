# The Event Queue

The application owns the main event queue. When we connect our subsystems to the application routine, we're able to be notified of any event. These events can be input ones, like: mouse-movement, mouse-scroll, key-press, window-resize; or game loop events, like: frame-start, frame-update, frame-end, draw-ui. This event queue pattern is a nice decoupling way of communicating between subsystems and some resource events.

# Game Loop Events

All theses member functions are optional. The connect function uses static reflections to check the existence of these functions. So, they must match the below signature.

```cpp
struct MySubSystem
{
    // Called once on the application start
    void onStart();

    // Called once on the application finish
    void onFinish();

    // Called before every frame, before onFrameUpdate()
    void onFrameStart(float delta);

    // Called every frame
    void onFrameUpdate(float delta);

    // Called every frame, after onFrameUpdate(). 
    // Note there is no `delta` param.
    void onFrameEnd();

    // Used for drawing debug user interface
    void onDrawGui();
};

```

To instantiate and connect the subsystem
```cpp
auto mySys = System<MySubSystem>{app};
```
When `mySys` goes out of scope, it disconnects from the application routine.

# Window Events

There is a slightly different approach for the window events.

```cpp
#include <spatial/common/EventQueue.h>
#include <spatial/desktop/PlatformEvent.h>
using namespace spatial;

struct MySubSystem
{
    // Called every time the window is resized
    void onEvent(const WindowResizedEvent& event);

    // Called every time the mouse is moved
    void onEvent(const MouseMovedEvent& event);
}
```

You just need to define `onEvent(const T&)` member function which T is the Event type.
There's a more common approach for handling mouse and keyboard input which we'll cover in the next topic.
