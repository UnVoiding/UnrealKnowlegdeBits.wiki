# Overview

`SThrobber` - a widget for displaying the progress of some action. By default looks like several dots fading in and out.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![SThrobber](https://i.imgur.com/7cXkRh5.gif)

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget) -> [`SProgressBar`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SProgressBar)

# Slate Arguments

## Wrappers for inherited properties
_No wrappers. (`SLeafWidget` has no properties to wrap)_

## Arguments

* `Style` - `FProgressBarStyle`. The style object - the collection of progress bar style data: `FSlateBrush BackgroundImage`, `FSlateBrush FillImage`, `FSlateBrush MarqueeImage`
* `BarFillType` - `EProgressBarFillType::Type (LeftToRight, RightToLeft, FillFromCenter, TopToBottom, BottomToTop)`. 
* `Percent` - `TOptional<float>`. Progress Bar fill percentage. To enable _marquee_ mode you need to set `Percent` argument default value `TOptional<float>()` meaning that the percent is indeterminate.
* `FillColorAndOpacity` - `FSlateColor`. The tint color of the filled space of the progress bar
* `BorderPadding` - `FVector2D`. Padding affects the filled part of the progress bar. Negative values for `y` are ignored. Negative values for `x` are honored but the filled part will never be visible outside of the `SProgressBar` regardless of the Widget's `Clipping` settings.
* `BackgroundImage` - `FSlateBrush`. Background image (unfilled space) of the progress bar.
* `FillImage` - `FSlateBrush`. Image of the filled space of the progress bar. The image will be stretched to fill the progress bar. The percentage will reveal more and more parts of the image.,
* `MarqueeImage` - `FSlateBrush`. Image to scroll along the progress bar in _marquee_ mode.
* `RefreshRate` - `float`. The slowest that this widget can tick when in slate sleep mode.

## Events
_No events_

# Key Capabilities

_No special capabilities_