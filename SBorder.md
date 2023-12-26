# Overview

`SBorder` - an area with some background, padding, alignment, and another widget in a single child content slot

UMG Widget: `UBorder`

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget) -> [`SBorder`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SBorder)

# Slate Arguments

## Wrappers for inherited properties
* `ContentScale` - `FVector2D`. Sets `ContentScale` property of parent class [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget)
* `ColorAndOpacity` - `FLinearColor`. Sets `ColorAndOpacity` property of parent class [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget)
* `ForegroundColor` - [`FSlateColor`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/FSlateColor). Sets `ForegroundColor` property of parent class [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget)

## Arguments

* `HAlign` - horizontal alignment of Slate Widget's 
* `VAlign` - TBD
* `Padding` - the padding of 
* `BorderImage` - TBD
* `DesiredSizeScale` - allows to apply multiplier this Slate Widget's (SBorder) desired size
* `BorderBackgroundColor` - [`FSlateColor`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/FSlateColor) of the border
* `ShowEffectWhenDisabled` - TBD
* `FlipForRightToLeftFlowDirection` - TBD

## Events
* `OnMouseButtonDown` - TBD
* `OnMouseButtonUp` - TBD
* `OnMouseMove` - TBD
* `OnMouseDoubleClick` - TBD

# Key Capabilities

_No special capabilities. Except for the ability to set argument values after widget construction_