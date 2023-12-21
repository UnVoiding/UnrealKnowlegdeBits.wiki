# Overview

`FSlateColor` is `USTRUCT` that can be a directly specified value, or the color can be pulled from a `WidgetStyle`.

The modes in which `FSlateColor` operates are:

* `ESlateColorStylingMode::UseColor_Foreground` - uses Foreground color from `WidgetStyle`
* `ESlateColorStylingMode::UseColor_Specified` - specified color such as black: `FLinearColor(0.0f, 0.0f, 0.0f)`
* `ESlateColorStylingMode::UseColor_Specified_Link` - this color will be linked to another FLinearColor and use its value
* `ESlateColorStylingMode::UseColor_Foreground_Subdued` - uses ForegroundSubdued color from `WidgetStyle`

# Constuctors

`FSlateColor()` - `FLinearColor(1.0f, 0.0f, 1.0f)` - has Fuchsia (Violet) color by default
`FSlateColor(const FLinearColor& InColor)` - will use specified color
`FSlateColor(const TSharedRef<FLinearColor>& InColor)` - will link this color to another `FLinearColor` and use its value
`FSlateColor::UseForeground()` - will use Foreground color from `WidgetStyle`
`FSlateColor::UseSubduedForeground()` - will use ForegroundSubdued color from `WidgetStyle`

# Key Capabilities
* `GetColor` - will get the `FLinearColor` but requires `InWidgetStyle` to get the value. Often is used inside `OnPaint` function of a Slate widget. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Full declaration: `const FLinearColor& GetColor( const FWidgetStyle& InWidgetStyle ) const`

Often when you know the color is specified it is used with default-constructed `InWidgetStyle`:

`SlateColor.GetColor(FWidgetStyle())`

