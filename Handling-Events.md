# The Event Bus

The application owns the main event bus. When we connect our subsystems to the application routine, we're able to be notified of any event. These events can be input ones, like: mouse-movement, mouse-scroll, key-press, window-resize; or gameloop events, like: frame-start, frame-update, frame-end, draw-ui.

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
};

```

To instantiate and connect the subsystem
```cpp
auto mySys = System<MySubSystem>{app};
```
When `mySys` goes out of scope, it disconnects from the application routine.

