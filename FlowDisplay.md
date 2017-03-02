In header [&lt;chameleon/flowDisplay.hpp&gt;](../blob/master/source/changeDetectionDisplay.hpp).

`chameleon::FlowDisplay` displays a stream of flow events.

```cpp
namespace chameleon {
    class FlowDisplay : public QOpenGLFunctions_3_3_Core {
        Q_OBJECT
        Q_INTERFACES(QQmlParserStatus)
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(float lengthToSpeedRatio READ lengthToSpeedRatio WRITE setLengthToSpeedRatio)
        Q_PROPERTY(float decay READ decay WRITE setDecay)
        public:
            FlowDisplay();

            /// setCanvasSize defines the display coordinates.
            /// The canvas size will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setLengthToSpeedRatio defines the length in pixels of the arrow representing a one-pixel-per-microsecond speed.
            /// The length to speed ratio will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setLengthToSpeedRatio(float lengthToSpeedRatio);

            /// lengthToSpeedRatio returns the currently used lengthToSpeedRatio.
            virtual float lengthToSpeedRatio();

            /// setDecay defines the flow decay.
            /// The decay will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setDecay(float decay);

            /// decay returns the currently used decay.
            virtual float decay() const;

            /// paintArea returns the paint area in window coordinates.
            virtual QRectF paintArea() const;

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

            /// componentComplete is called when all the qml values are binded.
            virtual void componentComplete();

        signals:

            /// paintAreaChanged notifies a paint area change.
            void paintAreaChanged(QRectF paintArea);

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
- `lengthToSpeedRatio` is the conversion ratio from speeds in pixels per microseconds to arrow lengths in pixels. As an example, with `lengthToSpeedRatio` set to `50000` (its default value), a `100 px/s` speed (`1e-6 px/μs`) will be represented by a 5 pixels long arrow.
- `decay` is the decay's time constant in microseconds.
- `Event` must have at least the properties `x`, `y`, `vx` and `vy`, where `vx` and `vy` are the flow speed alongside the x and y axis in pixels per microsecond.

`chameleon::ChangeDetectionDisplay` is associated with a `chameleon::ChangeDetectionDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class ChangeDetectionDisplayRenderer : public QObject, public QOpenGLFunctions {
        Q_OBJECT
        public:
            ChangeDetectionDisplayRenderer(const QSize& canvasSize, const float& decay, const QColor& backgroundColor);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(const QRectF& clearArea, const QRectF& paintArea, const int& windowHeight);

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

        public slots:

            /// paint sends commands to the GPU.
            void paint();
    };
}
```

- `clearArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `paintArea` is the rectangle inside clearArea in which the events will actually be drawn. `paintArea` has the same shape (ratio of width over height) as `canvasSize`.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).

A typical qml instantiation has the following syntax:

```qml
    ChangeDetectionDisplay {
        canvasSize: "304x240" // required
        decay: 1e5 // optional, defaults to 1e5
        backgroundColor: "#000000" // optional, defaults to "#000000"
    }
```