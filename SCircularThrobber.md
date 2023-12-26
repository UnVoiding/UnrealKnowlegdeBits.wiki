# Overview

`SCircularThrobber` - a widget for displaying the progress of some action. Several dots move in a circle. The dots are different in scale: each dot bigger than the previous one.

UMG widget: `UCircularThrobber` (simple wrapper)

![SCircularThrobber](https://i.imgur.com/FKByb9P.gif)

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SLeafWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SLeafWidget) -> [`SCircularThrobber`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCircularThrobber)

# Slate Arguments

## Wrappers for inherited properties
_No wrappers._

## Arguments

* `PieceImage` - `FSlateBrush`. The image will be used instead of the dot.
* `NumPieces` - `int32`. The number of dots.
* `Period` - `float`. The amount of time in seconds for a full circle.
* `Radius` - `float`. The radius of the circle.
* `ColorAndOpacity` - `FSlateColor`. Tint color and opacity of the dots.

## Events
_No events_
