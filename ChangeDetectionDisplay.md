In header [&lt;tarsier/changeDetectionDisplay.hpp&gt;](../blob/master/source/changeDetectionDisplay.hpp).

`chameleon::ChangeDetectionDisplay` displays a stream of DVS-like events.

```cpp
namespace chameleon {
    class ChangeDetectionDisplay : public QQuickItem {
        Q_OBJECT
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(float decay READ decay WRITE setDecay)
        Q_PROPERTY(float initialTimestamp READ initialTimestamp WRITE setInitialTimestamp)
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

            /// setInitialTimestamp defines the initial timestamp.
            /// The initial timestamp will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setInitialTimestamp(float initialTimestamp);

            /// initialTimestamp returns the initial timestamp.
            virtual float initialTimestamp() const;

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
- `initialTimestamp` is the initial timestamp used to compute decays.
- `Event` must have at least the properties `x`, `y` and `isIncrease`.

`chameleon::ChangeDetectionDisplay` is associated with a `chameleon::ChangeDetectionDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class ChangeDetectionDisplayRenderer : public QObject, public QOpenGLFunctions {
        Q_OBJECT
        public:
            ChangeDetectionDisplayRenderer(QSize canvasSize, float decay, float initialTimestamp);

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
- `initialTimestamp` is the initial timestamp used to compute decays.
- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).
- `Event` must have at least the properties `x`, `y` and `isIncrease`.