# Overview

`SSpinBox<NumericType>` (Most commonly: `SSpinBox<float>`, `SSpinBox<int32>`, `SSpinBox<double>`) - a widget for editing a numerical value. The value can be entered manually or manipulated using a mouse (drag anywhere on a spin box to change the value)

![SSpinBox](https://i.imgur.com/cw5tnwQ.png)

[`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget) -> [`SCompoundWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SCompoundWidget) -> [`SSpniBox<NumericType>`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SSpinBox)

# Slate Arguments

## Wrappers for inherited properties
_No wrappers._

## Arguments
* `Style` - `FSpinBoxStyle`.
* `Value` - `NumericType`. The value of the `SSpinBox`.
* `MinValue` - `TOptional<NumericType>`. The min value which can be set using the _input_ field.
* `MaxValue` - `TOptional<NumericType>`. The max value which can be set using the _input_ field.
* `MinSliderValue` - `TOptional<NumericType>`. The min value which can be set using the _slider_.
* `MaxSliderValue` - `TOptional<NumericType>`. The max value which can be set using the _slider_.
* `MinFractionalDigits` - `TOptional<int32>`. The minimum fractional digits the spin box displays, defaults to 1.
* `MaxFractionalDigits` - `TOptional<int32>`. The maximum fractional digits the spin box displays, defaults to 6.
* `AlwaysUsesDeltaSnap` - `bool`. TBD
* `Delta` - `NumericType`. TBD
* `ShiftMouseMovePixelPerDelta` - `int32`. TBD
* `LinearDeltaSensitivity` - `int32`. TBD
* `SupportDynamicSliderMaxValue` - `bool`. TBD
* `SupportDynamicSliderMinValue` - `bool`. TBD
* `SliderExponent` - `float`. TBD
* `SliderExponentNeutralValue` - `NumericType`. TBD
* `Font` - `FSlateFontInfo`. Font used in the input box
* `ContentPadding` - `FMargin`. Padding used in the input box
* `ClearKeyboardFocusOnCommit` - `bool`. TBD
* `SelectAllTextOnCommit` - `bool`. TBD
* `MinDesiredWidth` - `float`. TBD
* `Justification` - `ETextJustify::Type`. The justification of value in the input box.
* `TypeInterface` - TSharedPtr< INumericTypeInterface<NumericType> >. TBD
* `PreventThrottling` - `bool`. TBD

## Events
* `OnValueChanged` - `FOnValueChanged`.
* `OnValueCommitted` - `FOnValueCommitted`.
* `OnBeginSliderMovement` - `FSimpleDelegate`.
* `OnEndSliderMovement` - `FOnValueChanged`.
* `OnDynamicSliderMinValueChanged` - `FOnDynamicSliderMinMaxValueChanged`.
* `OnDynamicSliderMaxValueChanged` - `FOnDynamicSliderMinMaxValueChanged`.
* `ContextMenuExtender` - `FMenuExtensionDelegate`.