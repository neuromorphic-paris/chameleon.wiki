In header [&lt;chameleon/backgroundCleaner.hpp&gt;](../blob/master/source/backgroundCleaner.hpp).

`chameleon::BackgroundCleaner` is a clear component for the Chameleon library's displays. It fills the window with a color before drawing anything else. 

```cpp
namespace chameleon {
    class BackgroundCleaner : public QQuickItem {
        Q_OBJECT
        Q_INTERFACES(QQmlParserStatus)
        Q_PROPERTY(QColor color READ color WRITE setColor)
        public:
            BackgroundCleaner();

            /// setColor defines the clear color.
            /// The color will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setColor(QColor color);

            /// color returns the currently used color.
            virtual QColor color() const;

            /// componentComplete is called when all the qml values are binded.
            virtual void componentComplete();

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

- `color` is the color used to fill the window.

`chameleon::BackgroundCleaner` is associated with a `chameleon::BackgroundCleanerRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class BackgroundCleanerRenderer : public QObject, public QOpenGLFunctions_3_3_Core {
        Q_OBJECT
        public:
            BackgroundCleanerRenderer(const QColor& color);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(const QRectF& renderingArea, const int& windowHeight);

        public slots:

            /// paint sends commands to the GPU.
            void paint();
    };
}
```

- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).

A typical qml instantiation has the following syntax:

```qml
    BackgroundCleaner {
        color: "#000000" // optional, defaults to "#000000"
    }
```