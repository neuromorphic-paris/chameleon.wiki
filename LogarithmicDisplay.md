In header [&lt;tarsier/logarithmicDisplay.hpp&gt;](../blob/master/source/logarithmicDisplay.hpp).

`chameleon::LogarithmicDisplay` displays a stream of color events.

```cpp
namespace chameleon {
    class ColorDisplay : public QQuickItem {
    class LogarithmicDisplay : public QQuickItem {
        Q_OBJECT
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(QVector2D discards READ discards WRITE setDiscards)
        Q_PROPERTY(float discardRatio READ discardRatio WRITE setDiscardRatio)
        Q_PROPERTY(Colormap colormap READ colormap WRITE setColormap)
        public:

            /// Colormap defines the colormap used by the display.
            enum Colormap {Grey, Heat};
            Q_ENUM(Colormap)

            LogarithmicDisplay();

            /// setCanvasSize defines the display size in pixels.
            /// The size will be passed to the openGL renderer, therefore it should only be set once.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setDiscards defines the discards.
            /// If both the black and white discards are zero (default), the discards are computed automatically.
            virtual void setDiscards(QVector2D discards);

            /// discards returns the currently used discards.
            virtual QVector2D discards() const;

            /// setDiscardRatio defines the discards ratio.
            /// The discards ratio should be set only once.
            virtual void setDiscardRatio(float discardRatio);

            /// discardRatio returns the currently used discardRatio.
            virtual float discardRatio() const;

            /// setColormap defines the colormap.
            /// The colormap should be set only once.
            virtual void setColormap(Colormap colormap);

            /// colormap returns the currently used colormap.
            virtual Colormap colormap() const;

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

        signals:

            /// discardsChanged notifies a change in the discards.
            void discardsChanged(QVector2D discards);

        public slots:

            /// sync addapts the renderer to external changes.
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
- `discards` contains the black discard and the white discard (exposure measurement saturation boundaries).
- `whiteTimeDeltas` are the exposure measurements corresponding to a white scene.
- `discardRatio` is the relative amount of extremum values removed before the auto-computation of the discards.
- `Event` must have at least the properties `x`, `y`, `red`, `green` and `blue`.

`chameleon::ColorDisplay` is associated with a `chameleon::ColorDisplayRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class ColorDisplayRenderer : public QObject, public QOpenGLFunctions {
        Q_OBJECT
        public:
            ColorDisplayRenderer(QSize canvasSize, float discardRatio);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(QRectF renderingArea, int windowHeight);

            /// setDiscards defines the discards.
            /// If both the black and white discards are zero (default), the discards are computed automatically.
            virtual void setDiscards(QVector2D discards);

            /// setWhiteTimeDeltas defines the time deltas associated with the camera white point.
            virtual void setWhiteTimeDeltas(QVector3D whiteTimeDeltas);

            /// push adds an event to the display.
            template<typename Event>
            void push(Event event);

        signals:
            /// discardsChanged notifies a change in the discards.
            void discardsChanged(QVector2D discards);

        public slots:

            /// paint sends commands to the GPU.
            void paint();
    };
}
```

- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).