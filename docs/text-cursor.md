# Text cursor

These endpoints read the text cursor and move it. They are available on iOS and iPadOS.

## GET /session/{id}/wda/element/{uuid}/selectedTextRange

Returns the selected range of a text field, in UTF-16 code units: `{"location": 4, "length": 0}`.
A length of 0 is a cursor without a selection. Returns `null` if the element does not report a range.

The range can be read but not set: the accessibility server does not accept the value type that apps expect.

## POST /session/{id}/wda/pressKey

Presses one key in the element that has keyboard focus.

| Argument | Description |
|---|---|
| `key` | A character, or an [XCUIKeyboardKey](https://developer.apple.com/documentation/xctest/xcuikeyboardkey) constant name such as `XCUIKeyboardKeyDownArrow` |
| `modifierFlags` | Optional. The [XCUIKeyModifierFlags](https://developer.apple.com/documentation/xctest/xcuikeymodifierflags) to hold, as a number. Command is 16 |

The first shortcut after a field takes focus is sometimes ignored. Read `selectedTextRange` after each press to
confirm that the cursor moved.

These endpoints use private XCTest APIs, which may change between Xcode releases.
