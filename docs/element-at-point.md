# Element at a point

## POST /session/{id}/wda/elementAtPoint

Returns the element that accessibility hit testing finds at a point on the main screen. Use it just before a tap to
check that nothing covers the target. Available on iOS and iPadOS.

| Argument | Description |
|---|---|
| `x`, `y` | The point, in screen points |

The response has the element's `type`, `label` and `rect`, or is `null` if no element was found:

```json
{"type": "Button", "label": "Export", "rect": {"x": 20, "y": 640, "width": 160, "height": 40}}
```

The result can differ from the element that receives a touch:

- It is often a part of the control, such as a button's text or a switch's knob.
- In floating toolbars it can be a neighbouring item. Its `rect` then does not contain the point.
- A SwiftUI button that is covered by another one can be returned instead of the one on top.

This endpoint uses private XCTest APIs, which may change between Xcode releases.
