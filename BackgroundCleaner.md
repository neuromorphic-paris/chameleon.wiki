In header [&lt;tarsier/backgroundCleaner.hpp&gt;](../blob/master/source/backgroundCleaner.hpp).

`chameleon::BackgroundCleaner` is a clear component for the Chameleon library's displays. It fills the window with a color before drawing anything else. 



`chameleon::BackgroundCleaner` is associated with a `chameleon::BackgroundCleanerRenderer` to handle OpenGL calls.

```cpp
namespace chameleon {
    class BackgroundCleanerRenderer : public QObject, public QOpenGLFunctions {
        Q_OBJECT
        public:
            BackgroundCleanerRenderer(Color color);

            /// setRenderingArea defines the rendering area.
            virtual void setRenderingArea(QRect renderingArea, int windowHeight);



    };
}
```

- `color` is the color used to fill the window.
- `renderingArea` is the rectangle in which the display must be drawn, in screen coordinates.
- `windowHeight` is the total window height (used to convert from Qt coordinates to OpenGL coordinates).
