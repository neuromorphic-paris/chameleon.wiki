In header [&lt;chameleon/logarithmicDisplay.hpp&gt;](../blob/master/source/logarithmicDisplay.hpp).

`chameleon::LogarithmicDisplay` displays a stream of color events.

```cpp
namespace chameleon {
    class ColorDisplay : public QQuickItem {
    class LogarithmicDisplay : public QQuickItem {
        Q_OBJECT
        Q_INTERFACES(QQmlParserStatus)
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(QVector2D discards READ discards WRITE setDiscards NOTIFY discardsChanged)
        Q_PROPERTY(float discardRatio READ discardRatio WRITE setDiscardRatio)
        Q_PROPERTY(Colormap colormap READ colormap WRITE setColormap)
        Q_PROPERTY(QColor backgroundColor READ backgroundColor WRITE setBackgroundColor)
        Q_PROPERTY(QRectF paintArea READ paintArea)
        public:

            /// Colormap defines the colormap used by the display.
            enum Colormap {Grey, Heat, Jet};
            Q_ENUM(Colormap)

            LogarithmicDisplay();

            /// setCanvasSize defines the display coordinates.
            /// The canvas size will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setDiscards defines the discards.
            /// If both the black and white discards are zero (default), the discards are computed automatically.
            virtual void setDiscards(QVector2D discards);

            /// discards returns the currently used discards.
            virtual QVector2D discards() const;

            /// setDiscardRatio defines the discards ratio.
            /// The discards ratio will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setDiscardRatio(float discardRatio);

            /// discardRatio returns the currently used discardRatio.
            virtual float discardRatio() const;

            /// setColormap defines the colormap.
            /// The colormap will be passed to the openGL renderer, therefore it should only be set during qml construction.
            virtual void setColormap(Colormap colormap);

            /// colormap returns the currently used colormap.
            virtual Colormap colormap() const;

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

            /// discardsChanged notifies a change in the discards.
            void discardsChanged(QVector2D discards);

            /// paintAreaChanged notifies a paint area change.
            void paintAreaChanged(QRectF paintArea);

        public slots:

            /// sync adapts the renderer to external changes.
            void sync();

            /// cleanup resets the renderer.
            void cleanup();

            /// triggerDraw triggers a draw.
            void triggerDraw();

            /// updateDiscards updates the discards from a signal.
            void updateDiscards(QVector2D discards);
    };
}
```

- `canvasSize` is the pixel array size. As an example, if `x` is in the range `[0, 303]` and `y` is in the range `[0, 239]`, `canvasSize` must be `QSize(304, 240)`.
- `discards` contains the black discard and the white discard (exposure measurement saturation boundaries). Setting both the black and white discards to zero switches on the discards auto-computation.
- `discardRatio` is the relative amount of extremum values removed before the auto-computation of the discards (used only if both the black and white discards are zero).
- `colormap` determines how exposure measurements are mapped to pixel colors.
- `backgroundColor` is the color used to fill the component's strip used to compensate for the parent shape.
- `Event` must have at least the properties `x`, `y` and `timeDelta`.

`chameleon::LogarithmicDisplay` is associated with a `chameleon::LogarithmicDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class LogarithmicDisplayRenderer : public QObject, public QOpenGLFunctions_3_3_Core {
        Q_OBJECT
        public:
            LogarithmicDisplayRenderer(const QSize& canvasSize, const float& discardRatio, const std::size_t& colormap, const QColor& backgroundColor);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(const QRectF& renderingArea, const int& windowHeight);

            /// setDiscards defines the discards.
            /// If both the black and white discards are zero (default), the discards are computed automatically.
            virtual void setDiscards(QVector2D discards);

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

        signals:
            /// discardsChanged notifies a change in the discards.
            void discardsChanged(const QVector2D& discards);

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
    LogarithmicDisplay {
        canvasSize: "304x240" // required
        discards: Qt.vector2d(0, 0) // optional, defaults to Qt.vector2d(0, 0)
        discardRatio: 0.01 // optional, defaults to 0.01 
        colormap: LogarithmicDisplay.Grey // optional, defaults to LogarithmicDisplay.Grey
        backgroundColor: "#000000" // optional, defaults to "#000000"
    }
```