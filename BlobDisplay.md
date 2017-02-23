In header [&lt;chameleon/blobDisplay.hpp&gt;](../blob/master/source/blobDisplay.hpp).

`chameleon::BlobDisplay` displays gaussian blobs as ellipses.

```cpp
namespace chameleon {
    class ChangeDetectionDisplay : public QQuickItem {
        Q_OBJECT
        Q_PROPERTY(QSize canvasSize READ canvasSize WRITE setCanvasSize)
        Q_PROPERTY(QColor strokeColor READ strokeColor WRITE setStrokeColor)
        Q_PROPERTY(qreal strokeThickness READ strokeThickness WRITE setStrokeThickness)
        Q_PROPERTY(QColor fillColor READ fillColor WRITE setFillColor)
        Q_PROPERTY(qreal confidence READ confidence WRITE setConfidence)
        public:
            BlobDisplay(QQuickItem* parent = nullptr);

            /// setCanvasSize defines the display coordinates.
            virtual void setCanvasSize(QSize canvasSize);

            /// canvasSize returns the currently used canvasSize.
            virtual QSize canvasSize() const;

            /// setStrokeColor defines the stroke color for the blobs.
            virtual void setStrokeColor(QColor color);

            /// strokeColor returns the currently used stroke color.
            virtual QColor strokeColor() const;

            /// setStrokeThickness defines the stroke thickness for the blobs.
            virtual void setStrokeThickness(qreal thickness);

            /// strokeThickness returns the currently used stroke thickness.
            virtual qreal strokeThickness() const;

            /// setFillColor defines the fill color for the blobs.
            virtual void setFillColor(QColor color);

            /// fillColor returns the currently used fill color.
            virtual QColor fillColor() const;

            /// setConfidence defines the confidence level for gaussian representation.
            virtual void setConfidence(qreal confidence);

            /// confidence returns the currently used confidence level.
            virtual qreal confidence() const;

            /// promoteBlob adds a blob to the display or shows a hidden blob.
            template <typename Blob>
            void promoteBlob(std::size_t id, const Blob& blob);

            /// updateBlob changes a visible blob.
            template <typename Blob>
            void updateBlob(std::size_t id, const Blob& blob);

            /// demoteBlob hides a blob while keeping its data.
            template <typename Blob>
            void demoteBlob(std::size_t id, const Blob& blob);

            /// deleteBlob removes a blob from the display.
            template <typename Blob>
            void deleteBlob(std::size_t id, const Blob&);

            /// paint is called by the render thread when drawing is required.
            virtual void paint(QPainter* painter);
    };
}
```

- `confidence` is the confidence level used to compute an ellipse from a blob. The larger the confidence is, the larger the ellipse will be for a given blob. 
- `Blob` must have at least the properties `x`, `y`, `squaredSigmaX`, `sigmaXY` and `squaredSigmaY`.

```qml
    BlobDisplay {
        canvasSize: "304x240" // required
        strokeColor: "#000000" // optional, defaults to "#000000"
        strokeThickness: 1 // optional, defaults to 1
        fillColor: "#00000000" /// optional, defaults to "#00000000" (transparent)
    }
```
