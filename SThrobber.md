# Overview

`SThrobber` - a widget for displaying the progress of some action. By default looks like several dots fading in and out.

UMG widget: `UThrobber` (simple wrapper)

![SThrobber](https://i.imgur.com/gnvmLTz.gif)

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget) -> [`SThrobber`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SThrobber)

# Slate Arguments

## Wrappers for inherited properties
_No wrappers. (`SLeafWidget` has no properties to wrap)_

## Arguments

* `PieceImage` - `FSlateBrush`. The image will be used instead of the dot.
* `NumPieces` - `int32`. The number of dots.
* `Animate` - `EAnimation`. Type of animation stored in bit enum value. Can be `Vertical`, `Horizontal` and `Opacity` or combination thereof

## Events
_No events_

# Key Capabilities

_No special capabilities. Except for the ability to set argument values after widget construction_