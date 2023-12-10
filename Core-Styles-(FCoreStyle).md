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
"DefaultAppIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/DefaultAppIcon.png", Icon24x24);

"NormalFont" -> DefaultFont->Style("Regular", RegularTextSize);

"SmallFont" -> DefaultFont->Style("Regular", SmallTextSize);

"DefaultTextUnderline" -> FSlateImageBrush("{RootSearchDir}/Old/White.png", Icon8x8, FLinearColor::White, ESlateBrushTileType::Both);

// Text
"NormalText" -> FTextBlockStyle()
		.SetFont("NormalFont")
		.SetColorAndOpacity(FSlateColor::UseForeground())
		.SetShadowOffset(FVector2D::ZeroVector)
		.SetShadowColorAndOpacity(FLinearColor::Black)
		.SetHighlightColor(FLinearColor(0.02f, 0.3f, 0.0f))
		.SetHighlightShape(FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape.png", FMargin(3.f /8.f)));

"NormalUnderlinedText" -> FTextBlockStyle("NormalText")
    		.SetUnderlineBrush("DefaultTextUnderline");

"MonospacedText" -> FTextBlockStyle()
		.SetFont("Mono", 10)
		.SetColorAndOpacity(FSlateColor::UseForeground())
		.SetShadowOffset(FVector2D::ZeroVector)
		.SetShadowColorAndOpacity(FLinearColor::Black)
		.SetHighlightColor(FLinearColor(0.02f, 0.3f, 0.0f))
		.SetHighlightShape(FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape", FMargin(3.f/8.f)));

"MonospacedUnderlinedText" -> FTextBlockStyle("MonospacedText")
		.SetUnderlineBrush("DefaultTextUnderline");

"SmallText" = FTextBlockStyle("NormalText")
		.SetFont("Regular", SmallTextSize);

"SmallUnderlinedText" = FTextBlockStyle("SmallText")
		.SetUnderlineBrush("DefaultTextUnderline");

"EmbossedText" -> FTextBlockStyle("NormalText")
		.SetFont("Regular", 24)
		.SetColorAndOpacity(FLinearColor::Black )
		.SetShadowOffset( FVector2D(0.0f, 1.0f))
		.SetShadowColorAndOpacity(FLinearColor(0.8f, 0.8f, 0.8f, 0.5));

// Common brushes
"Checkerboard" -> FSlateImageBrush("{RootSearchDir}/Old/White.png", Icon16x16, FLinearColor::White, ESlateBrushTileType::Both);

"GenericWhiteBox" -> FSlateImageBrush("{RootSearchDir}/Old/White.png", Icon16x16);

"BlackBrush" -> FSlateColorBrush(FLinearColor::Black);

"WhiteBrush" -> FSlateColorBrush(FLinearColor::White);

"BoxShadow" -> FSlateBoxBrush("{RootSearchDir}/Common/BoxShadow.png" FMargin( 5.0f / 64.0f));

"FocusRectangle" -> FSlateBorderBrush("{RootSearchDir}/Old/DashedBorder.png", FMargin(6.0f / 32.0f), FLinearColor(1, 1, 1, 0.5));

// Important colors

"DefaultForeground" -> FLinearColor(0.72f, 0.72f, 0.72f, 1.f)

"InvertedForeground" -> FLinearColor(0.0f, 0.0f, 0.0f)

"SelectorColor" -> FLinearColor(0.701f, 0.225f, 0.003f)

"SelectionColor" -> FLinearColor(0.728f, 0.364f, 0.003f)

"SelectionColor_Inactive" -> FLinearColor(0.25f, 0.25f, 0.25f)

"SelectionColor_Pressed" -> FLinearColor(0.701f, 0.225f, 0.003f)

// Convenient transparent/invisible elements

"NoBrush" -> FSlateNoResource();
"NoBorder" -> FSlateNoResource();
"NoBorder.Normal" -> FSlateNoResource();
"NoBorder.Hovered" -> FSlateNoResource();
"NoBorder.Pressed" -> FSlateNoResource();
"NoBorder" -> FButtonStyle()
		.SetNormal(FSlateNoResource())
		.SetHovered(FSlateNoResource())
		.SetPressed(FSlateNoResource())
		.SetNormalPadding(FMargin(0.0f, 0.0f, 0.0f, 1.0f))
		.SetPressedPadding(FMargin(0.0f, 1.0f, 0.0f, 0.0f));

// Error Reporting
"ErrorReporting.Box" -> FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape", FMargin(3.f / 8.f));
"ErrorReporting.EmptyBox" -> FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape_Empty", FMargin(3.f / 8.f));
"ErrorReporting.BackgroundColor" -> FLinearColor(0.35f, 0.0f, 0.0f);
"ErrorReporting.WarningBackgroundColor" -> FLinearColor(0.828f, 0.364f, 0.003f);
"ErrorReporting.ForegroundColor" -> FLinearColor::White;

// Cursor icons
"SoftwareCursor_Grab" -> FSlateImageBrush("{RootSearchDir}/Icons/cursor_grab", Icon16x16);                     // white Win hand grab icon
"SoftwareCursor_CardinalCross" -> FSlateImageBrush("{RootSearchDir}/Icons/cursor_cardinal_cross", Icon24x24);  // 

// Common icons
"TrashCan" -> FSlateImageBrush("{RootSearchDir}/Icons/TrashCan", FVector2D(64, 64));             // colored grey bin icon
"TrashCan_Small" -> FSlateImageBrush("{RootSearchDir}/Icons/TrashCan_Small", FVector2D(18, 18)); // colored grey bin icon
"Icons.Cross" -> FSlateImageBrush("{RootSearchDir}/Icons/Cross_12x", Icon12x12);                 // white cross
"Icons.Denied" -> FSlateImageBrush("{RootSearchDir}/Icons/denied_16x", Icon16x16);               // white cancel sign
"Icons.Error" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_error_16x", Icon16x16);            // red exclamation mark
"Icons.Help" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_help_16x", Icon16x16);              // colored blue question mark sign
"Icons.Info" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_info_16x", Icon16x16);              // colored blue "i" icon
"Icons.Warning" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_warning_16x", Icon16x16);        // colored orange "!" icon
"Icons.Download" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_Downloads_16x", Icon16x16);     // white down arrow icon



// other
"DemoRecording.CursorPing" -> FSlateImageBrush("{RootSearchDir}/Common/CursorPing.png", FVector2D(31,31));


```