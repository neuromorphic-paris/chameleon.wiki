In header [&lt;chameleon/colorDisplay.hpp&gt;](../blob/master/source/colorDisplay.hpp).

`chameleon::ColorDisplay` displays a stream of color events without tone-mapping.

```cpp
namespace chameleon {
    class ColorDisplay : public QQuickItem {
        Q_OBJECT
        Q_INTERFACES(QQmlParserStatus)
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(QColor backgroundColor READ backgroundColor WRITE setBackgroundColor)
        Q_PROPERTY(QRectF paintArea READ paintArea)
        public:
            ColorDisplay();

            /// setCanvasSize defines the display coordinates.
            /// The canvas size will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setBackgroundColor defines the background color used to compensate the parent's shape.
            /// The background color will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setBackgroundColor(QColor backgroundColor)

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

            /// sync adapts the renderer to external changes.
            void sync();

            /// cleanup resets the renderer.
            void cleanup();

            /// triggerDraw triggers a draw.
            void triggerDraw();
    };
}
```

- `canvasSize` is the pixel array size. As an example, if `x` is in the range `[0, 303]` and `y` is in the range `[0, 239]`, `canvasSize` must be `QSize(304, 240)`.
- `backgroundColor` is the color used to fill the component's strip used to compensate for the parent shape.
- `Event` must have at least the properties `x`, `y`, `r`, `g` and `b`. The color components `r`, `g` and `b` must be in the range `[0, 1]`.

`chameleon::ColorDisplay` is associated with a `chameleon::ColorDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class ColorDisplayRenderer : public QObject, public QOpenGLFunctions_3_3_Core {
        Q_OBJECT
        public:
            ColorDisplayRenderer(const QSize& canvasSize, const QColor& backgroundColor);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(const QRectF& renderingArea, const int& windowHeight);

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
    ColorDisplay {
        canvasSize: "304x240" // required
        backgroundColor: "#000000" // optional, defaults to "#000000"
    }
```