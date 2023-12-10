# CoreStyles

This page is a collection of styles defined in CoreStyles that are used in the Unreal Engine. Mostly it is a copy-paste from `CoreStyle.cpp` with some changes. E.g. instead of copy-pasting the whole `Create` function itself I made some changes I thought would bring more clarity and brevity to this. The notation is:

"Style name" -> StyleDefinition

In StyleDefinition **I adjusted** parts referring to already defined styles by using simple strings: `SetFont("NormalFont")`. Default fonts by the way can be found [here](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/Default-Fonts)

Some other variables:

EngineContentDir = (example) c:/Program Files/Epic Games/UE_4.27/Engine/Content/

RootSearchDir = (example) c:/Program Files/Epic Games/UE_4.27/Engine/Content/Slate/

RegularTextSize = 9

SmallTextSize = 8

```
"DefaultAppIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/DefaultAppIcon.png", ...)

"NormalFont" -> DefaultFont->Style("Regular", RegularTextSize)

"SmallFont" -> DefaultFont->Style("Regular", SmallTextSize )

"DefaultTextUnderline" -> FSlateImageBrush("{RootSearchDir}/Old/White.png")

"NormalText" -> FTextBlockStyle()
    .SetFont("NormalFont")
    .SetColorAndOpacity(FSlateColor::UseForeground())
    .SetShadowOffset(FVector2D::ZeroVector)
    .SetShadowColorAndOpacity(FLinearColor::Black)
    .SetHighlightColor(FLinearColor(0.02f, 0.3f, 0.0f))
    .SetHighlightShape(FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape.png", FMargin(3.f /8.f)));

"NormalUnderlinedText" -> FTextBlockStyle(NormalText)
    .SetUnderlineBrush("DefaultTextUnderline");

"MonospacedText" -> FTextBlockStyle()
		.SetFont("Mono", 10)
		.SetColorAndOpacity(FSlateColor::UseForeground())
		.SetShadowOffset(FVector2D::ZeroVector)
		.SetShadowColorAndOpacity(FLinearColor::Black)
		.SetHighlightColor(FLinearColor(0.02f, 0.3f, 0.0f))
		.SetHighlightShape(FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape", FMargin(3.f/8.f)));

"MonospacedUnderlinedText" -> FTextBlockStyle(MonospacedText)
		.SetUnderlineBrush("DefaultTextUnderline");
```