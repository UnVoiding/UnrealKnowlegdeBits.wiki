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
"DefaultAppIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/DefaultAppIcon.png", Icon24x24);                           // white unreal engine logo 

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
"Checkerboard" -> FSlateImageBrush("{RootSearchDir}/Old/White.png", Icon16x16, FLinearColor::White, ESlateBrushTileType::Both);   // 16x16px grey/white checkerboard

"GenericWhiteBox" -> FSlateImageBrush("{RootSearchDir}/Old/White.png", Icon16x16);                                                // 1x1px white

"BlackBrush" -> FSlateColorBrush(FLinearColor::Black);

"WhiteBrush" -> FSlateColorBrush(FLinearColor::White);

"BoxShadow" -> FSlateBoxBrush("{RootSearchDir}/Common/BoxShadow.png" FMargin( 5.0f / 64.0f));                                     // blurred black square

"FocusRectangle" -> FSlateBorderBrush("{RootSearchDir}/Old/DashedBorder.png", FMargin(6.0f / 32.0f), FLinearColor(1, 1, 1, 0.5)); // dashed square border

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
"ErrorReporting.Box" -> FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape.png", FMargin(3.f / 8.f));            // rounderd white square 
"ErrorReporting.EmptyBox" -> FSlateBoxBrush("{RootSearchDir}/Common/TextBlockHighlightShape_Empty.png", FMargin(3.f / 8.f)); // rounderd white square border
"ErrorReporting.BackgroundColor" -> FLinearColor(0.35f, 0.0f, 0.0f);
"ErrorReporting.WarningBackgroundColor" -> FLinearColor(0.828f, 0.364f, 0.003f);
"ErrorReporting.ForegroundColor" -> FLinearColor::White;

// Cursor icons
"SoftwareCursor_Grab" -> FSlateImageBrush("{RootSearchDir}/Icons/cursor_grab", Icon16x16);                     // white Win hand grab icon
"SoftwareCursor_CardinalCross" -> FSlateImageBrush("{RootSearchDir}/Icons/cursor_cardinal_cross", Icon24x24);  // white Win move icon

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

// Tool panels
"ToolPanel.GroupBorder" -> FSlateBoxBrush("{RootSearchDir}/Common/GroupBorder.png", FMargin(4.0f/16.0f));  // grey rounded square
"Debug.Border" -> FSlateBoxBrush("{RootSearchDir}/Common/DebugBorder.png", 4.0f/16.0f);                    // white square border

// Popup text
"PopupText.Background" -> FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background.png", FMargin(8.0f/64.0f));  // greyish square with some gradient?

// Generic command icons
"GenericCommands.Undo" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_undo_16px.png", Icon16x16);      // curved white arrow back
"GenericCommands.Redo" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_redo_16px.png", Icon16x16);      // curved white arrow forward

"GenericCommands.Copy" -> FSlateImageBrush("{RootSearchDir}/Icons/Edit/icon_Edit_Copy_16x.png", Icon16x16);            // blue copy icon
"GenericCommands.Cut" -> FSlateImageBrush("{RootSearchDir}/Icons/Edit/icon_Edit_Cut_16x.png", Icon16x16);              // scissors icon
"GenericCommands.Delete" -> FSlateImageBrush("{RootSearchDir}/Icons/Edit/icon_Edit_Delete_16x.png", Icon16x16);        // red cross and bin icon
"GenericCommands.Paste" -> FSlateImageBrush("{RootSearchDir}/Icons/Edit/icon_Edit_Paste_16x.png", Icon16x16);          // notepad icon
"GenericCommands.Duplicate" -> FSlateImageBrush("{RootSearchDir}/Icons/Edit/icon_Edit_Duplicate_16x.png", Icon16x16);  // blue duplicate icon
"GenericCommands.Rename" -> FSlateImageBrush("{RootSearchDir}/Icons/Edit/icon_Edit_Rename_16x.png", Icon16x16);       // white star with blue underline

// SVerticalBox Drag & Drop icon
"VerticalBoxDragIndicator" -> FSlateImageBrush("{RootSearchDir}/Common/VerticalBoxDragIndicator.png", FVector2D(6, 45));           // two long doted columns icon
"VerticalBoxDragIndicatorShort" -> FSlateImageBrush("{RootSearchDir}/Common/VerticalBoxDragIndicatorShort.png", FVector2D(6, 15)); // two short doted columns icon

// SScrollBar defaults...
"Scrollbar" -> FScrollBarStyle()
		.SetVerticalTopSlotImage(FSlateImageBrush("{RootSearchDir}/Common/Scrollbar_Background_Vertical.png", FVector2D(8, 8)))        // vertical white line
		.SetVerticalBottomSlotImage(FSlateImageBrush("{RootSearchDir}/Common/Scrollbar_Background_Vertical.png", FVector2D(8, 8)))
		.SetHorizontalTopSlotImage(FSlateImageBrush("{RootSearchDir}/Common/Scrollbar_Background_Horizontal.png", FVector2D(8, 8)))    // horizontal white line
		.SetHorizontalBottomSlotImage(FSlateImageBrush("{RootSearchDir}/Common/Scrollbar_Background_Horizontal.png", FVector2D(8, 8)))
		.SetNormalThumbImage( FSlateBoxBrush("{RootSearchDir}/Common/Scrollbar_Thumb.png", FMargin(4.f/16.f) ) )                       // white rounded square
		.SetDraggedThumbImage( FSlateBoxBrush("{RootSearchDir}/Common/Scrollbar_Thumb.png", FMargin(4.f/16.f) ) )
		.SetHoveredThumbImage( FSlateBoxBrush("{RootSearchDir}/Common/Scrollbar_Thumb.png", FMargin(4.f/16.f) ) );

"Button" -> FButtonStyle()
		.SetNormal( FSlateBoxBrush("{RootSearchDir}/Common/Button.png", FVector2D(32,32), 8.0f/32.0f ) )             // gradient square button background
		.SetHovered( FSlateBoxBrush("{RootSearchDir}/Common/Button_Hovered.png", FVector2D(32,32), 8.0f/32.0f ) )    // lighter version of above
		.SetPressed( FSlateBoxBrush("{RootSearchDir}/Common/Button_Pressed.png", FVector2D(32,32), 8.0f/32.0f ) )    // darker version of the first
		.SetNormalPadding( FMargin( 2,2,2,2 ) )
		.SetPressedPadding( FMargin( 2,3,2,1 ) );

// SComboButton and SComboBox defaults...
"ComboButton" -> FComboButtonStyle()
			.SetButtonStyle("Button")
			.SetDownArrowImage(FSlateImageBrush("{RootSearchDir}/Common/ComboArrow.png", Icon8x8))                // down looking triangle
			.SetMenuBorderBrush(FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background.png", FMargin(8.0f/64.0f))) 
			.SetMenuBorderPadding(FMargin(0.0f));

"ComboBox" -> FComboBoxStyle()
			.SetComboButtonStyle("ComboButton");

// SMessageLogListing
"MessageLogListingComboButton" -> FComboButtonStyle()
			.SetButtonStyle(NoBorder)
			.SetDownArrowImage(FSlateImageBrush("{RootSearchDir}/Common/ComboArrow.png", Icon8x8))
			.SetMenuBorderBrush(FSlateNoResource())
			.SetMenuBorderPadding(FMargin(0.0f));

// SEditableComboBox defaults...
"EditableComboBox.Add" -> FSlateImageBrush("{RootSearchDir}/Icons/PlusSymbol_12x.png", Icon12x12);          // white plus symbol
"EditableComboBox.Delete" -> FSlateImageBrush("{RootSearchDir}/Icons/Cross_12x.png", Icon12x12);            // white diagonal cross
"EditableComboBox.Rename" -> FSlateImageBrush("{RootSearchDir}/Icons/ellipsis_12x.png", Icon12x12);         // white squre dot ellipsis
"EditableComboBox.Accept" -> FSlateImageBrush("{RootSearchDir}/Common/Check.png", Icon16x16);               // white check sign

// SCheckBox defaults...
"Checkbox" -> FCheckBoxStyle()
			.SetCheckBoxType(ESlateCheckBoxType::CheckBox)
			.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox.png", Icon16x16 ) )                     // greyish white square 
			.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox.png", Icon16x16 ) )
			.SetUncheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Hovered.png", Icon16x16, FLinearColor( 0.5f, 0.5f, 0.5f ) ) )  // whitish rounded square
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Checked_Hovered.png", Icon16x16 ) )       // whitish rounded square with check sign inside
			.SetCheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Checked_Hovered.png", Icon16x16, FLinearColor( 0.5f, 0.5f, 0.5f ) ) )
			.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Checked.png", Icon16x16 ) )        // whitish rounded square with check sign inside
			.SetUndeterminedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined.png", Icon16x16 ) )     // whitish rounded square with cross-hatching inside
			.SetUndeterminedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined_Hovered.png", Icon16x16 ) )  // whitish rounded square with greyish cross-hatching inside
			.SetUndeterminedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined_Hovered.png", Icon16x16, FLinearColor( 0.5f, 0.5f, 0.5f ) ) );

/* Set images for various transparent SCheckBox states ... */
"TransparentCheckBox" -> FCheckBoxStyle()
			.SetCheckBoxType(ESlateCheckBoxType::ToggleButton)
			.SetUncheckedImage( FSlateNoResource() )
			.SetUncheckedHoveredImage( FSlateNoResource() )
			.SetUncheckedPressedImage( FSlateNoResource() )
			.SetCheckedImage( FSlateNoResource() )
			.SetCheckedHoveredImage( FSlateNoResource() )
			.SetCheckedPressedImage( FSlateNoResource() )
			.SetUndeterminedImage( FSlateNoResource() )
			.SetUndeterminedHoveredImage( FSlateNoResource() )
			.SetUndeterminedPressedImage( FSlateNoResource() );

/* Default Style for a toggleable button */
"ToggleButtonCheckbox" -> FCheckBoxStyle()
			.SetCheckBoxType(ESlateCheckBoxType::ToggleButton)
			.SetUncheckedImage( FSlateNoResource() )
			.SetUncheckedHoveredImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) )       // rounded white square
			.SetUncheckedPressedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) )
			.SetCheckedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) )
			.SetCheckedHoveredImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor ) )
			.SetCheckedPressedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) );;

/* Style for a toggleable button that mimics the coloring and look of a Table Row */
"ToggleButtonRowStyle" -> FCheckBoxStyle()
			.SetCheckBoxType(ESlateCheckBoxType::ToggleButton)
			.SetUncheckedImage(FSlateNoResource())
			.SetUncheckedHoveredImage(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor_Inactive)) // white square
			.SetUncheckedPressedImage(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor_Inactive))
			.SetCheckedImage(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor))
			.SetCheckedHoveredImage(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor))
			.SetCheckedPressedImage(FSlateBoxBrush("{RootSearchDir}/Common/Selector.png", 4.0f / 16.0f, SelectorColor));

/* A radio button is actually just a SCheckBox box with different images */
/* Set images for various radio button (SCheckBox) states ... */
"RadioButton" ->  FCheckBoxStyle()
			.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )            // grey circle
			.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetUncheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Selected_16x.png", Icon16x16 ) )                // white knob icon
			.SetCheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Selected_16x.png", Icon16x16, SelectionColor ) )
			.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor_Pressed ) )
			.SetUndeterminedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetUndeterminedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor ) )
			.SetUndeterminedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor_Pressed ) );

// SEditableText defaults...
FSlateBrush* SelectionBackground = new FSlateBoxBrush("{RootSearchDir}/Common/EditableTextSelectionBackground.png", FMargin(4.f/16.f));  // white square
FSlateBrush* SelectionTarget = new FSlateBoxBrush("{RootSearchDir}/Old/DashedBorder.png", FMargin(6.0f/32.0f), FLinearColor( 0.0f, 0.0f, 0.0f, 0.75f));
FSlateBrush* CompositionBackground = new FSlateBorderBrush("{RootSearchDir}/Old/HyperlinkDotted.png",  FMargin(0,0,0,3/16.0f));          // several white dots in a row

"NormalEditableText" -> FEditableTextStyle()
			.SetBackgroundImageSelected(*SelectionBackground)
			.SetBackgroundImageComposing(*CompositionBackground)
			.SetCaretImage(FSlateImageBrush("GenericWhiteBox"));
"EditableText.SelectionBackground" -> SelectionBackground;
"EditableText.SelectionTarget" -> SelectionTarget;
"EditableText.CompositionBackground" -> CompositionBackground;

// SEditableTextBox defaults...
"NormalEditableTextBox" -> FEditableTextBoxStyle()
		.SetBackgroundImageNormal( FSlateBoxBrush("{RootSearchDir}/Common/TextBox.png", FMargin(4.0f/16.0f) ) )            // rounded whitish square
		.SetBackgroundImageHovered( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Hovered.png", FMargin(4.0f/16.0f) ) )   // rounded whitish square with white border
		.SetBackgroundImageFocused( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Hovered.png", FMargin(4.0f/16.0f) ) )
		.SetBackgroundImageReadOnly( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_ReadOnly.png", FMargin(4.0f/16.0f) ) ) // grey square
		.SetScrollBarStyle( ScrollBar );

"DarkEditableTextBox" -> FEditableTextBoxStyle()
		.SetBackgroundImageNormal(FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Dark.png", FMargin(4.0f / 16.0f)))          // same but darker
		.SetBackgroundImageHovered(FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Hovered_Dark.png", FMargin(4.0f / 16.0f))) // same but darker
		.SetBackgroundImageFocused(FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Hovered_Dark.png", FMargin(4.0f / 16.0f)))
		.SetBackgroundImageReadOnly(FSlateBoxBrush("{RootSearchDir}/Common/TextBox_ReadOnly.png", FMargin(4.0f / 16.0f)))
		.SetScrollBarStyle(ScrollBar);

// SSpinBox defaults...


// other
"DemoRecording.CursorPing" -> FSlateImageBrush("{RootSearchDir}/Common/CursorPing.png", FVector2D(31,31)); // white ring


```