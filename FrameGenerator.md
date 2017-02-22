In header [&lt;chameleon/recorder.hpp&gt;](../blob/master/source/recorder.hpp).

`chameleon::Recorder` takes screenshots of the window.

```cpp
namespace chameleon {
    class Recorder : public QQuickItem {
        Q_OBJECT
        Q_PROPERTY(unsigned int interval READ interval WRITE setInterval)
        Q_PROPERTY(QString directory READ directory WRITE setDirectory)
        Q_PROPERTY(int initialTimestamp READ initialTimestamp WRITE setInitialTimestamp)
        public:
            Recorder();

            /// setInterval defines the screenshots interval.
            virtual void setInterval(unsigned int interval);

            /// interval returns the interval between two frames in microseconds.
            virtual unsigned int interval() const;

            /// setDirectory defines the directory for saving the screenshots.
            virtual void setDirectory(QString directory);

            /// directory returns the current directory for saving the screenshots.
            virtual QString directory() const;

            /// setInitialTimestamp defines the initial timestamp.
            virtual void setInitialTimestamp(int initialTimestamp);

            /// initialTimestamp returns the initial timestamp.
            virtual int initialTimestamp() const;

            /// push updates the recorder timestamp.
            /// push must be called before pushing the associated event to the other displays.
            virtual void push(int64_t timestamp);

        signals:
            /// rendered notifies a successful image save.
            void rendered(unsigned int shotIndex, int timestamp);

        public slots:

            /// sync adapts the renderer to external changes.
            void sync();

            /// cleanup resets the renderer.
            void cleanup();

            /// triggerDraw triggers a draw.
            void triggerDraw();

            /// acknowledgeRender resumes the event handling after a successful render.
            void acknowledgeRender();

            /// closing is called when the window is about to be closed.
            void closing();
    };
}
```

- `interval` is the duration between two screenshots in microseconds.
- `directory` is the path of the directory inside which screenshots will be saved as indexed png images. If `directory` is an empty string, the recording is disabled. This can be used to start and stop the recorder. The directory will be created if it does not exist.
- `initialTimestamp` is the timestamp used as time origin.
- `timestamp` is the current timestamp in microseconds.

Every time a render happens, the signal `rendered` is triggered. The recorder then enters a waiting state in which the function `push` does not return. The waiting state will not be exited until `acknowledgeRender` is called.

`chameleon::Recorder` is associated with a `chameleon::RecorderRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class BackgroundCleanerRenderer : public QObject, public QOpenGLFunctions {
        Q_OBJECT
        public:
            RecorderRenderer();

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(QRect renderingArea, int windowHeight);

            /// writeTo waits for a complete render, takes a screenshots and writes it to a file.
            virtual void writeTo(QString filename);

        public slots:

            /// beforeRenderingCallback must be called when a rendering starts.
            void beforeRenderingCallback();

            /// paint sends commands to the GPU.
            void paint();
    };
}
```

- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).
- `filename` is the path of the image to save.