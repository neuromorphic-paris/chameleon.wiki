In header [&lt;chameleon/changeDetectionDisplay.hpp&gt;](../blob/master/source/changeDetectionDisplay.hpp).

`chameleon::ChangeDetectionDisplay` displays a stream of DVS-like events.

```cpp
namespace chameleon {
    class ChangeDetectionDisplay : public QQuickItem {
        Q_OBJECT
        Q_INTERFACES(QQmlParserStatus)
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(float decay READ decay WRITE setDecay)
        Q_PROPERTY(QColor increaseColor READ increaseColor WRITE setIncreaseColor)
        Q_PROPERTY(QColor idleColor READ idleColor WRITE setIdleColor)
        Q_PROPERTY(QColor decreaseColor READ decreaseColor WRITE setDecreaseColor)
        Q_PROPERTY(QColor backgroundColor READ backgroundColor WRITE setBackgroundColor)
        Q_PROPERTY(QRectF paintArea READ paintArea)
        public:
            ChangeDetectionDisplay();

            /// setCanvasSize defines the display coordinates.
            /// The canvas size will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setDecay defines the pixel decay.
            /// The decay will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setDecay(float decay);

            /// decay returns the currently used decay.
            virtual float decay() const;

            /// setIncreaseColor defines the color used to represent increasing light.
            /// The increase color will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setIncreaseColor(QColor increaseColor);

            /// increaseColor returns the currently used increaseColor.
            virtual QColor increaseColor() const;

            /// setIdleColor defines the color used to represent idle pixels.
            /// The idle color will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setIdleColor(QColor idleColor);

            /// idleColor returns the currently used idleColor.
            virtual QColor idleColor() const;

            /// setDecreaseColor defines the color used to represent decreasing light.
            /// The decrease color will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setDecreaseColor(QColor decreaseColor);

            /// decreaseColor returns the currently used decreaseColor.
            virtual QColor decreaseColor() const;

            /// setBackgroundColor defines the background color used to compensate the parent's shape.
            /// The background color will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setBackgroundColor(QColor backgroundColor);

            /// backgroundColor returns the currently used backgroundColor.
            virtual QColor backgroundColor() const;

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
- `decay` is the decay's time constant in microseconds.
- `increaseColor` is the color used to represent increasing light. An exponential decay is used as weight to linearly combine `increaseColor` and `idleColor` on pixels which last event is a light increase.
- `idleColor` is the color used to represent idle pixels.
- `decreaseColor` is the color used to represent decreasing light. An exponential decay is used as weight to linearly combine `decreaseColor` and `idleColor` on pixels which last event is a light decrease.
- `backgroundColor` is the color used to fill the component's strip used to compensate for the parent shape.
- `Event` must have at least the properties `x`, `y` and `isIncrease`.

`chameleon::ChangeDetectionDisplay` is associated with a `chameleon::ChangeDetectionDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class ChangeDetectionDisplayRenderer : public QObject, public QOpenGLFunctions_3_3_Core {
        Q_OBJECT
        public:
            ChangeDetectionDisplayRenderer(
                const QSize& canvasSize, 
                const float& decay, 
                const QColor& increaseColor,
                const QColor& idleColor,
                const QColor& decreaseColor,
                const QColor& backgroundColor
            );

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
        increaseColor: "#ffffff" // optional, defaults to "#ffffff"
        idleColor: "#808080" // optional, defaults to "#808080"
        decreaseColor: "#000000" // optional, defaults to "#000000"
        backgroundColor: "#000000" // optional, defaults to "#000000"
    }
```