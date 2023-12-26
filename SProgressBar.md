# Overview

`SProgressBar` - a widget for displaying the progress of some action. Can display progress in _regular_ or _marquee_ mode. 

_Regular_ mode is when the completion progress of operation is displayed by filling the bar with some image or color: the more it is filled in the more closer to completion the action is. 

![SProgressBar](https://i.imgur.com/pURciDe.png)

_Marquee_ mode is a mode when we cannot determine the percentage of how complete the action is. We just want to show that the action is in progress. That is achieved by scrolling some image along the bar to show indefinitite progress.

To enable marquee mode you need to set `Percent` argument default value `TOptional<float>()` meaning that percent is undeterminate.

![SProgressBar (marquee type)](https://i.imgur.com/R7J4Gay.gif)

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SLeafWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SLeafWidget) -> [`SProgressBar`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SProgressBar)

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