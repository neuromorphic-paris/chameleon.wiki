In header [&lt;tarsier/changeDetectionDisplay.hpp&gt;](../blob/master/source/changeDetectionDisplay.hpp).

`chameleon::ChangeDetectionDisplay` displays a stream of DVS-like events.

```cpp
namespace chameleon {
    class BackgroundCleaner : public QQuickItem {
        Q_OBJECT
        Q_PROPERTY(QColor color READ color WRITE setColor)
        public:
            BackgroundCleaner();

            /// setColor defines the clear color.
            /// The color will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setColor(QColor color);

            /// color returns the currently used color.
            virtual QColor color() const;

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

- `color` is the color used to fill the window.

`chameleon::BackgroundCleaner` is associated with a `chameleon::BackgroundCleanerRenderer` to handle OpenGL calls.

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

- `Event` must have at least the properties `x`, `y` and `isIncrease`.
- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).