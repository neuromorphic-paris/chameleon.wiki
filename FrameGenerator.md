In header [&lt;chameleon/frameGenerator.hpp&gt;](../blob/master/source/frameGenerator.hpp).

`chameleon::FrameGenerator` saves screenshots of the rendering window.

```cpp
namespace chameleon {
    class FrameGenerator : public QQuickItem {
        Q_OBJECT
        public:
            FrameGenerator();

            /// saveFrameTo triggers a frame render and stores the resulting png image to the given file.
            virtual void saveFrameTo(const std::string& filename);

        public slots:

            /// sync adapts the renderer to external changes.
            void sync();

            /// cleanup resets the renderer.
            void cleanup();

            /// triggerDraw triggers a draw.
            void triggerDraw();

            /// closing is called when the window is about to be closed.
            void closing();
    };
}
```

- `filename` is the file to save the screenshot to. This function will fail if the directory containing the file to be created does not exist.

`chameleon::FrameGenerator` is associated with a `chameleon::FrameGeneratorRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class FrameGeneratorRenderer : public QObject, public QOpenGLFunctions_3_3_Core {
        Q_OBJECT
        public:
            FrameGeneratorRenderer();

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(const QRect& captureArea, const int& windowHeight);

            /// saveFrameTo waits for a complete render, takes a screenshots and writes it to a file.
            virtual void saveFrameTo(const QString& filename);

        public slots:

            /// beforeRenderingCallback must be called when a rendering starts.
            void beforeRenderingCallback();

            /// afterRenderingCallback is called when a rendering ends.
            void afterRenderingCallback();

            /// closing is called when the window is about to be closed.
            void closing();
    };
}
```

- `captureArea` is the rectangle to turn into a frame, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).
- `filename` is the path of the image to save.

A typical qml instantiation has the following syntax:

```qml
    FrameGenerator {}
```