In header [&lt;tarsier/changeDetectionDisplay.hpp&gt;](../blob/master/source/changeDetectionDisplay.hpp).

`chameleon::ChangeDetectionDisplay` displays a stream of DVS-like events.

```cpp
namespace chameleon {
    class ChangeDetectionDisplay : public QQuickItem {
        Q_OBJECT
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(float decay READ decay WRITE setDecay)
        Q_PROPERTY(float currentTimestamp READ currentTimestamp WRITE setCurrentTimestamp)
        public:
            ChangeDetectionDisplay();

            /// setCanvasSize defines the display size in pixels.
            /// The size will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setDecay defines the pixel decay.
            /// The decay will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setDecay(float decay);

            /// decay returns the currently used decay.
            virtual float decay() const;

            /// setCurrentTimestamp defines the initial timestamp.
            /// The current timestamp will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setCurrentTimestamp(float currentTimestamp);

            /// currentTimestamp returns the initial timestamp.
            virtual float currentTimestamp() const;

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

        public slots:

            /// sync addapts the renderer to external changes.
            void sync();

            /// cleanup resets the renderer.
            void cleanup();

            /// triggerDraw triggers a draw.
            void triggerDraw();
    };
}
```

- `canvasSize` is the pixel array size. As an example, if `x` is in the range `[0, 303]` and `y` is in the range `[0, 239]`, `canvasSize` must be `QSize(304, 240)`.
- `decay` is the decay's time constant in microseconds.
- `currentTimestamp` is the initial timestamp.
- `Event` must have at least the properties `x`, `y` and `isIncrease`.

`chameleon::ChangeDetectionDisplay` is associated with a `chameleon::ChangeDetectionDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class ChangeDetectionDisplayRenderer : public QObject, public QOpenGLFunctions {
        Q_OBJECT
        public:
            ChangeDetectionDisplayRenderer(QSize canvasSize, float decay, float currentTimestamp = 0);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(QRectF renderingArea, int windowHeight);

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

        public slots:

            /// paint sends commands to the GPU.
            void paint();
    };
}
```

- `canvasSize` is the pixel array size. As an example, if `x` is in the range `[0, 303]` and `y` is in the range `[0, 239]`, `canvasSize` must be `QSize(304, 240)`.
- `decay` is the decay's time constant in microseconds.
- `currentTimestamp` is the initial timestamp.
- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).
- `Event` must have at least the properties `x`, `y` and `isIncrease`.