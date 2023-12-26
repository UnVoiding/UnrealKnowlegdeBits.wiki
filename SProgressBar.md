# Overview

`SProgressBar` - a widget for displaying the progress of some action. Can display progress in _regular_ or _marquee_ mode. 

UMG Widget: `UProgressBar` (simple wrapper)

* _Regular_ mode is when the completion progress of operation is displayed by filling the bar with some image or color: the more it is filled in the more closer to completion the action is. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![SProgressBar](https://i.imgur.com/pURciDe.png)

* _Marquee_ mode is a mode when we cannot determine the percentage of how complete the action is. We just want to show that the action is in progress. That is achieved by scrolling some image along the bar to show indefinite progress.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![SProgressBar (marquee type)](https://i.imgur.com/R7J4Gay.gif)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To enable _marquee_ mode you need to set `Percent` argument default value `TOptional<float>()` meaning that the percent is indeterminate.

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SLeafWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SLeafWidget) -> [`SProgressBar`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SProgressBar)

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

_No special capabilities. Except for the ability to set argument values after widget construction_