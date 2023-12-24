# Overview

`SProgressBar` - a widget for displaying the progress of some action

`SWidget` -> `SLeafWidget` -> `SProgressBar`

# Slate Arguments

## Wrappers for inherited properties
_No wrappers. (`SLeafWidget` has no properties to wrap)_

## Arguments

* `Style` - `FProgressBarStyle`. The style object - the collection of progress bar style data: `FSlateBrush BackgroundImage`, `FSlateBrush FillImage`, `FSlateBrush MarqueeImage`
* `BarFillType` - `EProgressBarFillType::Type (LeftToRight, RightToLeft, FillFromCenter, TopToBottom, BottomToTop)`. 
* `Percent` - `TOptional<float>`. Progress Bar fill percentage.
* `FillColorAndOpacity` - `FSlateColor`. The tint color of the filled space of the progress bar
* `BorderPadding` - `FVector2D`. Negative values s
* `BackgroundImage` - `FSlateBrush`.
* `FillImage` - `FSlateBrush`.
* `MarqueeImage` - `FSlateBrush`.
* `RefreshRate` - `float`.

## Events
* `OnMouseButtonDown` - when the mouse is pressed in the widget

# Key Capabilities

_No special capabilities_