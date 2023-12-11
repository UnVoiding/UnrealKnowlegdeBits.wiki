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

// SInlineEditableTextBlock
FTextBlockStyle InlineEditableTextBlockReadOnly = FTextBlockStyle(NormalText)
			.SetColorAndOpacity FSlateColor::UseForeground())
			.SetShadowOffset(FVector2D::ZeroVector)
			.SetShadowColorAndOpacity(FLinearColor::Black);

FTextBlockStyle InlineEditableTextBlockSmallReadOnly = FTextBlockStyle(InlineEditableTextBlockReadOnly)
			.SetFont(SmallText.Font);

FEditableTextBoxStyle InlineEditableTextBlockEditable = FEditableTextBoxStyle()
			.SetFont(NormalText.Font)
			.SetBackgroundImageNormal( FSlateBoxBrush("{RootSearchDir}/Common/TextBox.png", FMargin(4.0f/16.0f) ) )
			.SetBackgroundImageHovered( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Hovered.png", FMargin(4.0f/16.0f) ) )
			.SetBackgroundImageFocused( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Hovered.png", FMargin(4.0f/16.0f) ) )
			.SetBackgroundImageReadOnly( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_ReadOnly.png", FMargin(4.0f/16.0f) ) )
			.SetScrollBarStyle( ScrollBar );

FEditableTextBoxStyle InlineEditableTextBlockSmallEditable = FEditableTextBoxStyle(InlineEditableTextBlockEditable)
			.SetFont(SmallText.Font);

"InlineEditableTextBlockStyle" -> FInlineEditableTextBlockStyle()
			.SetTextStyle(InlineEditableTextBlockReadOnly)
			.SetEditableTextBoxStyle(InlineEditableTextBlockEditable);

"InlineEditableTextBlockSmallStyle" -> FInlineEditableTextBlockStyle()
			.SetTextStyle(InlineEditableTextBlockSmallReadOnly)
			.SetEditableTextBoxStyle(InlineEditableTextBlockSmallEditable);

// SSuggestionTextBox defaults...
"SuggestionTextBox.Background" -> FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background.png", FMargin(8.0f/64.0f) ) );  // white square border
"SuggestionTextBox.Text" -> FTextBlockStyle()
			.SetFont( DefaultFont->Style("Regular", RegularTextSize))
			.SetColorAndOpacity( FLinearColor(FColor(0xffaaaaaa)));

// SToolTip defaults...
"ToolTip.Font" -> DefaultFont->Style("Regular", SmallTextSize));
"ToolTip.Background" -> FSlateBoxBrush("{RootSearchDir}/Old/ToolTip_Background.png", FMargin(8.0f / 64.0f)));              // greyish square with border
"ToolTip.LargerFont" -> DefaultFont->Style("Regular", RegularTextSize));
"ToolTip.BrightBackground" -> FSlateBoxBrush("{RootSearchDir}/Old/ToolTip_BrightBackground.png", FMargin(8.0f / 64.0f)));  // whitish square with border

// SBorder defaults...
"Border" -> FSlateBorderBrush("{RootSearchDir}/Old/Border.png", 4.0f/16.0f);      // greish square border blured inside

// TODO: below are not processed by me part of the file

// SHyperlink defaults...
	{
		FButtonStyle HyperlinkButton = FButtonStyle()
			.SetNormal(FSlateBorderBrush("{RootSearchDir}/Old/HyperlinkDotted.png", FMargin(0,0,0,3/16.0f) ) )
			.SetPressed(FSlateNoResource() )
			.SetHovered(FSlateBorderBrush("{RootSearchDir}/Old/HyperlinkUnderline.png", FMargin(0,0,0,3/16.0f) ) );

		FHyperlinkStyle Hyperlink = FHyperlinkStyle()
			.SetUnderlineStyle(HyperlinkButton)
			.SetTextStyle(NormalText)
			.SetPadding(FMargin(0.0f));
"Hyperlink" ->  Hyperlink);
	}

	// SProgressBar defaults...
	{
"ProgressBar" ->  FProgressBarStyle()
			.SetBackgroundImage( FSlateBoxBrush("{RootSearchDir}/Common/ProgressBar_Background.png", FMargin(5.f/12.f) ) )
			.SetFillImage( FSlateBoxBrush("{RootSearchDir}/Common/ProgressBar_Fill.png", FMargin(5.f/12.f), FLinearColor( 1.0f, 0.22f, 0.0f )  ) )
			.SetMarqueeImage( FSlateImageBrush("{RootSearchDir}/Common/ProgressBar_Marquee.png", FVector2D(20,12), FLinearColor::White, ESlateBrushTileType::Horizontal ) )
			);
	}

	// SThrobber, SCircularThrobber defaults...
	{
"Throbber.Chunk" -> FSlateImageBrush("{RootSearchDir}/Common/Throbber_Piece.png", FVector2D(16,16) ) );
"Throbber.CircleChunk" -> FSlateImageBrush("{RootSearchDir}/Common/Throbber_Piece.png", FVector2D(8,8) ) );
	}

	// SExpandableArea defaults...
	{
"ExpandableArea" ->  FExpandableAreaStyle()
			.SetCollapsedImage( FSlateImageBrush("{RootSearchDir}/Common/TreeArrow_Collapsed.png", Icon10x10, DefaultForeground ) )
			.SetExpandedImage( FSlateImageBrush("{RootSearchDir}/Common/TreeArrow_Expanded.png", Icon10x10, DefaultForeground ) )
			);
"ExpandableArea.TitleFont" ->  DefaultFont->Style( "Bold", 8 ) );
"ExpandableArea.Border" -> FSlateBoxBrush("{RootSearchDir}/Common/GroupBorder.png", FMargin(4.0f/16.0f) ) );
	}

	// SSearchBox defaults...
	{
		const FEditableTextBoxStyle SpecialEditableTextBoxStyle = FEditableTextBoxStyle()
			.SetBackgroundImageNormal( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Special.png", FMargin(8.0f/32.0f) ) )
			.SetBackgroundImageHovered( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Special_Hovered.png", FMargin(8.0f/32.0f) ) )
			.SetBackgroundImageFocused( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_Special_Hovered.png", FMargin(8.0f/32.0f) ) )
			.SetBackgroundImageReadOnly( FSlateBoxBrush("{RootSearchDir}/Common/TextBox_ReadOnly.png", FMargin(4.0f/16.0f) ) )
			.SetScrollBarStyle( ScrollBar );

"SearchBox" ->  FSearchBoxStyle()
			.SetTextBoxStyle( SpecialEditableTextBoxStyle )
			.SetUpArrowImage( FSlateImageBrush("{RootSearchDir}/Common/UpArrow.png", Icon8x8 ) )
			.SetDownArrowImage( FSlateImageBrush("{RootSearchDir}/Common/DownArrow.png", Icon8x8 ) )
			.SetGlassImage( FSlateImageBrush("{RootSearchDir}/Common/SearchGlass.png", Icon16x16 ) )
			.SetClearImage( FSlateImageBrush("{RootSearchDir}/Common/X.png", Icon16x16 ) )
			);
	}

	// SSlider and SVolumeControl defaults...
	{
		FSliderStyle SliderStyle = FSliderStyle()
			.SetNormalBarImage(FSlateColorBrush(FColor::White))
			.SetHoveredBarImage(FSlateColorBrush(FColor::White))
			.SetDisabledBarImage(FSlateColorBrush(FLinearColor::Gray))
			.SetNormalThumbImage( FSlateImageBrush("{RootSearchDir}/Common/Button.png", FVector2D(8.0f, 14.0f) ) )
			.SetHoveredThumbImage(FSlateImageBrush("{RootSearchDir}/Common/Button.png", FVector2D(8.0f, 14.0f)))
			.SetDisabledThumbImage( FSlateImageBrush("{RootSearchDir}/Common/Button_Disabled.png", FVector2D(8.0f, 14.0f) ) )
			.SetBarThickness(2.0f);
"Slider" ->  SliderStyle );

"VolumeControl" ->  FVolumeControlStyle()
			.SetSliderStyle( SliderStyle )
			.SetHighVolumeImage( FSlateImageBrush("{RootSearchDir}/Common/VolumeControl_High.png", Icon16x16 ) )
			.SetMidVolumeImage( FSlateImageBrush("{RootSearchDir}/Common/VolumeControl_Mid.png", Icon16x16 ) )
			.SetLowVolumeImage( FSlateImageBrush("{RootSearchDir}/Common/VolumeControl_Low.png", Icon16x16 ) )
			.SetNoVolumeImage( FSlateImageBrush("{RootSearchDir}/Common/VolumeControl_Off.png", Icon16x16 ) )
			.SetMutedImage( FSlateImageBrush("{RootSearchDir}/Common/VolumeControl_Muted.png", Icon16x16 ) )
			);
	}

	// SSpinBox defaults...
	{
"SpinBox" ->  FSpinBoxStyle()
			.SetBackgroundBrush( FSlateBoxBrush("{RootSearchDir}/Common/Spinbox.png", FMargin(4.0f/16.0f) ) )
			.SetHoveredBackgroundBrush( FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Hovered.png", FMargin(4.0f/16.0f) ) )
			.SetActiveFillBrush( FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Fill.png", FMargin(4.0f/16.0f, 4.0f/16.0f, 8.0f/16.0f, 4.0f/16.0f) ) )
			.SetInactiveFillBrush( FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Fill_Hovered.png", FMargin(4.0f/16.0f) ) )
			.SetArrowsImage( FSlateImageBrush("{RootSearchDir}/Common/SpinArrows.png", Icon12x12 ) )
			.SetForegroundColor( InvertedForeground )
			);
	}

	// SNumericEntryBox defaults...
	{
"NumericEntrySpinBox" ->  FSpinBoxStyle()
			.SetBackgroundBrush( FSlateNoResource() )
			.SetHoveredBackgroundBrush( FSlateNoResource() )
			.SetActiveFillBrush( FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Fill_Hovered.png", FMargin(4.0f/16.0f) ) )
			.SetInactiveFillBrush( FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Fill.png", FMargin(4.0f/16.0f, 4.0f/16.0f, 8.0f/16.0f, 4.0f/16.0f) ) )
			.SetArrowsImage( FSlateImageBrush("{RootSearchDir}/Common/SpinArrows.png", Icon12x12 ) )
			.SetTextPadding( FMargin(0.0f) )
			.SetForegroundColor( InvertedForeground )
			);

"NumericEntrySpinBox_Dark" ->  FSpinBoxStyle()
			.SetBackgroundBrush(FSlateNoResource())
			.SetHoveredBackgroundBrush(FSlateNoResource())
			.SetActiveFillBrush(FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Fill_Hovered_Dark.png", FMargin(4.0f / 16.0f)))
			.SetInactiveFillBrush(FSlateBoxBrush("{RootSearchDir}/Common/Spinbox_Fill_Dark.png", FMargin(4.0f / 16.0f, 4.0f / 16.0f, 8.0f / 16.0f, 4.0f / 16.0f)))
			.SetArrowsImage(FSlateImageBrush("{RootSearchDir}/Common/SpinArrows.png", Icon12x12))
			.SetTextPadding(FMargin(0.0f))
			.SetForegroundColor(InvertedForeground)
			);

"NumericEntrySpinBox.Decorator" -> FSlateBoxBrush("{RootSearchDir}/Common/TextBoxLabelBorder.png", FMargin(5.0f/16.0f) ) );

"NumericEntrySpinBox.NarrowDecorator" -> FSlateBoxBrush("{RootSearchDir}/Common/TextBoxLabelBorder.png", FMargin(2.0f/16.0f, 4.0f/16.0f, 2.0f/16.0f, 4.0f/16.0f) ) );
	}

	// SColorPicker defaults...
	{
"ColorPicker.Border" -> FSlateBoxBrush("{RootSearchDir}/Common/GroupBorder.png", FMargin(4.0f/16.0f) ) );
"ColorPicker.AlphaBackground" -> FSlateImageBrush("{RootSearchDir}/Common/Checker.png", Icon16x16, FLinearColor::White, ESlateBrushTileType::Both ) );
"ColorPicker.EyeDropper" -> FSlateImageBrush("{RootSearchDir}/Icons/eyedropper_16px.png", Icon16x16) );
"ColorPicker.Font" ->  DefaultFont->Style( "Regular", 10 ) );
"ColorPicker.Mode" -> FSlateImageBrush("{RootSearchDir}/Common/ColorPicker_Mode_16x.png", Icon16x16) );
"ColorPicker.Separator" -> FSlateImageBrush("{RootSearchDir}/Common/ColorPicker_Separator.png", FVector2D(2.0f, 2.0f) ) );
"ColorPicker.Selector" -> FSlateImageBrush("{RootSearchDir}/Common/Circle.png", FVector2D(8, 8) ) );
"ColorPicker.Slider" ->  FSliderStyle()
			.SetDisabledThumbImage( FSlateImageBrush("{RootSearchDir}/Common/ColorPicker_SliderHandle.png", FVector2D(8.0f, 32.0f)) )
			.SetNormalThumbImage( FSlateImageBrush("{RootSearchDir}/Common/ColorPicker_SliderHandle.png", FVector2D(8.0f, 32.0f)) )
			.SetHoveredThumbImage( FSlateImageBrush("{RootSearchDir}/Common/ColorPicker_SliderHandle.png", FVector2D(8.0f, 32.0f)) )
			);
	}

	// SColorSpectrum defaults...
	{
"ColorSpectrum.Spectrum" -> FSlateImageBrush("{RootSearchDir}/Common/ColorSpectrum.png", FVector2D(256, 256) ) );
"ColorSpectrum.Selector" -> FSlateImageBrush("{RootSearchDir}/Common/Circle.png", FVector2D(8, 8) ) );
	}

	// SColorThemes defaults...
	{
"ColorThemes.DeleteButton" -> FSlateImageBrush("{RootSearchDir}/Common/X.png", Icon16x16) );
	}

	// SColorWheel defaults...
	{
"ColorWheel.HueValueCircle" -> FSlateImageBrush("{RootSearchDir}/Common/ColorWheel.png", FVector2D(192, 192) ) );
"ColorWheel.Selector" -> FSlateImageBrush("{RootSearchDir}/Common/Circle.png", FVector2D(8, 8) ) );
	}

	// SColorGradingWheel defaults...
	{
"ColorGradingWheel.HueValueCircle" -> FSlateImageBrush("{RootSearchDir}/Common/ColorGradingWheel.png", FVector2D(192, 192)));
"ColorGradingWheel.Selector" -> FSlateImageBrush("{RootSearchDir}/Common/Circle.png", FVector2D(8, 8)));
	}

	// SSplitter
	{
"Splitter" ->  FSplitterStyle()
			.SetHandleNormalBrush( FSlateNoResource() )
			.SetHandleHighlightBrush( FSlateImageBrush("{RootSearchDir}/Common/SplitterHandleHighlight.png", Icon8x8, FLinearColor::White ) )
			);
	}

	// TableView defaults...
	{
		const FTableRowStyle DefaultTableRowStyle = FTableRowStyle()
			.SetEvenRowBackgroundBrush(FSlateNoResource())
			.SetEvenRowBackgroundHoveredBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, FLinearColor(1.0f, 1.0f, 1.0f, 0.1f)))
			.SetOddRowBackgroundBrush(FSlateNoResource())
			.SetOddRowBackgroundHoveredBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, FLinearColor(1.0f, 1.0f, 1.0f, 0.1f)))
			.SetSelectorFocusedBrush(FSlateBorderBrush("{RootSearchDir}/Common/Selector.png", FMargin(4.f / 16.f), SelectorColor))
			.SetActiveBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor))
			.SetActiveHoveredBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor))
			.SetInactiveBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor_Inactive))
			.SetInactiveHoveredBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, SelectionColor_Inactive))
			.SetActiveHighlightedBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, HighlightColor))
			.SetInactiveHighlightedBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, FSlateColor(FLinearColor(.1f, .1f, .1f))))

			.SetTextColor(DefaultForeground)
			.SetSelectedTextColor(InvertedForeground)
			.SetDropIndicator_Above(FSlateBoxBrush("{RootSearchDir}/Common/DropZoneIndicator_Above.png", FMargin(10.0f / 16.0f, 10.0f / 16.0f, 0, 0), SelectionColor))
			.SetDropIndicator_Onto(FSlateBoxBrush("{RootSearchDir}/Common/DropZoneIndicator_Onto.png", FMargin(4.0f / 16.0f), SelectionColor))
			.SetDropIndicator_Below(FSlateBoxBrush("{RootSearchDir}/Common/DropZoneIndicator_Below.png", FMargin(10.0f / 16.0f, 0, 0, 10.0f / 16.0f), SelectionColor));
"TableView.Row" ->  DefaultTableRowStyle);

		const FTableRowStyle DarkTableRowStyle = FTableRowStyle(DefaultTableRowStyle)
			.SetEvenRowBackgroundBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, FLinearColor(0.0f, 0.0f, 0.0f, 0.1f)))
			.SetOddRowBackgroundBrush(FSlateImageBrush("{RootSearchDir}/Common/Selection.png", Icon8x8, FLinearColor(0.0f, 0.0f, 0.0f, 0.1f)));
"TableView.DarkRow" ->  DarkTableRowStyle);

"TreeArrow_Collapsed" -> FSlateImageBrush("{RootSearchDir}/Common/TreeArrow_Collapsed.png", Icon10x10, DefaultForeground ) );
"TreeArrow_Collapsed_Hovered" -> FSlateImageBrush("{RootSearchDir}/Common/TreeArrow_Collapsed_Hovered.png", Icon10x10, DefaultForeground ) );
"TreeArrow_Expanded" -> FSlateImageBrush("{RootSearchDir}/Common/TreeArrow_Expanded.png", Icon10x10, DefaultForeground ) );
"TreeArrow_Expanded_Hovered" -> FSlateImageBrush("{RootSearchDir}/Common/TreeArrow_Expanded_Hovered.png", Icon10x10, DefaultForeground ) );

		const FTableColumnHeaderStyle TableColumnHeaderStyle = FTableColumnHeaderStyle()
			.SetSortPrimaryAscendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortUpArrow.png", Icon8x4))
			.SetSortPrimaryDescendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortDownArrow.png", Icon8x4))
			.SetSortSecondaryAscendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortUpArrows.png", Icon16x4))
			.SetSortSecondaryDescendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortDownArrows.png", Icon16x4))
			.SetNormalBrush( FSlateBoxBrush("{RootSearchDir}/Common/ColumnHeader.png", 4.f/32.f ) )
			.SetHoveredBrush( FSlateBoxBrush("{RootSearchDir}/Common/ColumnHeader_Hovered.png", 4.f/32.f ) )
			.SetMenuDropdownImage( FSlateImageBrush("{RootSearchDir}/Common/ColumnHeader_Arrow.png", Icon8x8 ) )
			.SetMenuDropdownNormalBorderBrush( FSlateBoxBrush("{RootSearchDir}/Common/ColumnHeaderMenuButton_Normal.png", 4.f/32.f ) )
			.SetMenuDropdownHoveredBorderBrush( FSlateBoxBrush("{RootSearchDir}/Common/ColumnHeaderMenuButton_Hovered.png", 4.f/32.f ) );
"TableView.Header.Column" ->  TableColumnHeaderStyle );

		const FTableColumnHeaderStyle TableLastColumnHeaderStyle = FTableColumnHeaderStyle()
			.SetSortPrimaryAscendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortUpArrow.png", Icon8x4))
			.SetSortPrimaryDescendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortDownArrow.png", Icon8x4))
			.SetSortSecondaryAscendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortUpArrows.png", Icon16x4))
			.SetSortSecondaryDescendingImage(FSlateImageBrush("{RootSearchDir}/Common/SortDownArrows.png", Icon16x4))
			.SetNormalBrush( FSlateNoResource() )
			.SetHoveredBrush( FSlateBoxBrush("{RootSearchDir}/Common/LastColumnHeader_Hovered.png", 4.f/32.f ) )
			.SetMenuDropdownImage( FSlateImageBrush("{RootSearchDir}/Common/ColumnHeader_Arrow.png", Icon8x8 ) )
			.SetMenuDropdownNormalBorderBrush( FSlateBoxBrush("{RootSearchDir}/Common/ColumnHeaderMenuButton_Normal.png", 4.f/32.f ) )
			.SetMenuDropdownHoveredBorderBrush( FSlateBoxBrush("{RootSearchDir}/Common/ColumnHeaderMenuButton_Hovered.png", 4.f/32.f ) );

		const FSplitterStyle TableHeaderSplitterStyle = FSplitterStyle()
			.SetHandleNormalBrush( FSlateNoResource() )
			.SetHandleHighlightBrush( FSlateImageBrush("{RootSearchDir}/Common/HeaderSplitterGrip.png", Icon8x8 ) );

"TableView.Header" ->  FHeaderRowStyle()
			.SetColumnStyle( TableColumnHeaderStyle )
			.SetLastColumnStyle( TableLastColumnHeaderStyle )
			.SetColumnSplitterStyle( TableHeaderSplitterStyle )
			.SetBackgroundBrush( FSlateBoxBrush("{RootSearchDir}/Common/TableViewHeader.png", 4.f/32.f ) )
			.SetForegroundColor( DefaultForeground )
			);
	}

	// MultiBox
	{
"MultiBox.GenericToolBarIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_generic_toolbar.png", Icon40x40 ) );
"MultiBox.GenericToolBarIcon.Small" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_generic_toolbar.png", Icon20x20 ) );

"MultiBox.DeleteButton" ->  FButtonStyle() 
			.SetNormal ( FSlateImageBrush("{RootSearchDir}//Docking/CloseApp_Hovered.png", Icon16x16 ) )
			.SetPressed( FSlateImageBrush("{RootSearchDir}//Docking/CloseApp_Pressed.png", Icon16x16 ) )
			.SetHovered( FSlateImageBrush("{RootSearchDir}//Docking/CloseApp_Hovered.png", Icon16x16 ) )
			);

"MultiboxHookColor" ->  FLinearColor(0.f, 1.f, 0.f, 1.f) );
	}

	// ToolBar
	{
"ToolBar.Background" -> FSlateBoxBrush("{RootSearchDir}/Common/GroupBorder.png", FMargin(4.0f/16.0f) ) );
"ToolBar.Icon" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_tab_toolbar_16px.png", Icon16x16 ) );
"ToolBar.Expand" -> FSlateImageBrush("{RootSearchDir}/Icons/toolbar_expand_16x.png", Icon16x16) );
"ToolBar.SubMenuIndicator" -> FSlateImageBrush("{RootSearchDir}/Common/SubmenuArrow.png", Icon8x8 ) );
"ToolBar.SToolBarComboButtonBlock.Padding" ->  FMargin(4.0f,0.0f));
"ToolBar.SToolBarButtonBlock.Padding" ->  FMargin(4.0f,0.0f));
"ToolBar.SToolBarCheckComboButtonBlock.Padding" ->  FMargin(4.0f,0.0f));
"ToolBar.SToolBarButtonBlock.CheckBox.Padding" ->  FMargin(4.0f,0.0f) );
"ToolBar.SToolBarComboButtonBlock.ComboButton.Color" ->  DefaultForeground );

"ToolBar.Block.IndentedPadding" ->  FMargin( 18.0f, 2.0f, 4.0f, 4.0f ) );
"ToolBar.Block.Padding" ->  FMargin( 2.0f, 2.0f, 4.0f, 4.0f ) );

"ToolBar.Separator" -> FSlateColorBrush( FLinearColor(FColor(48, 48, 48)) ) );
"ToolBar.Separator.Padding" ->  FMargin( 8.f, 0.f, 8.f, 0.f) );

"ToolBar.Label" ->  FTextBlockStyle(NormalText) .SetFont( DefaultFont->Style( "Regular", 9 ) ) );
"ToolBar.EditableText" ->  FEditableTextBoxStyle(NormalEditableTextBoxStyle) .SetFont( DefaultFont->Style( "Regular", 9 ) ) );
"ToolBar.Keybinding" ->  FTextBlockStyle(NormalText) .SetFont( DefaultFont->Style( "Regular", 8 ) ) );

"ToolBar.Heading" ->  FTextBlockStyle(NormalText)
			.SetFont( DefaultFont->Style( "Regular", 8 ) )
			.SetColorAndOpacity( FLinearColor( 0.4f, 0.4, 0.4f, 1.0f ) ) );

		/* Create style for "ToolBar.CheckBox" widget ... */
		const FCheckBoxStyle ToolBarCheckBoxStyle = FCheckBoxStyle()
			.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox.png", Icon14x14 ) )
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Checked.png",  Icon14x14 ) )
			.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14 ) )
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Checked_Hovered.png", Icon14x14 ) )
			.SetUncheckedPressedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14, FLinearColor( 0.5f, 0.5f, 0.5f ) ) )
			.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Checked_Hovered.png", Icon14x14, FLinearColor( 0.5f, 0.5f, 0.5f ) ) )
			.SetUndeterminedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined.png", Icon14x14 ) )
			.SetUndeterminedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined_Hovered.png", Icon14x14 ) )
			.SetUndeterminedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined_Hovered.png", Icon14x14, FLinearColor( 0.5f, 0.5f, 0.5f ) ) );
		/* ... and add new style */
"ToolBar.CheckBox" ->  ToolBarCheckBoxStyle );

		/* Read-only checkbox that appears next to a menu item */
		/* Set images for various SCheckBox states associated with read-only toolbar check box items... */
		const FCheckBoxStyle BasicToolBarCheckStyle = FCheckBoxStyle()
			.SetUncheckedImage(FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14))
			.SetUncheckedHoveredImage(FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14))
			.SetUncheckedPressedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14))
			.SetCheckedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14))
			.SetCheckedHoveredImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14))
			.SetCheckedPressedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14))
			.SetUndeterminedImage(FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14))
			.SetUndeterminedHoveredImage(FSlateNoResource())
			.SetUndeterminedPressedImage(FSlateNoResource());
"ToolBar.Check" ->  BasicToolBarCheckStyle);

		// This radio button is actually just a check box with different images
		/* Create style for "ToolBar.RadioButton" widget ... */
		const FCheckBoxStyle ToolbarRadioButtonCheckBoxStyle = FCheckBoxStyle()
				.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
				.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Selected_16x.png",  Icon16x16 ) )
				.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor ) )
				.SetCheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor ) )
				.SetUncheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor_Pressed ) )
				.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Selected_16x.png", Icon16x16, SelectionColor_Pressed ) );
		/* ... and add new style */
"ToolBar.RadioButton" ->  ToolbarRadioButtonCheckBoxStyle );

		/* Create style for "ToolBar.ToggleButton" widget ... */
		const FCheckBoxStyle ToolBarToggleButtonCheckBoxStyle = FCheckBoxStyle()
				.SetCheckBoxType( ESlateCheckBoxType::ToggleButton )
				.SetUncheckedImage( FSlateNoResource() )
				.SetUncheckedPressedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) )
				.SetUncheckedHoveredImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) )
				.SetCheckedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) )
				.SetCheckedHoveredImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) )
				.SetCheckedPressedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor ) );
		/* ... and add new style */
"ToolBar.ToggleButton" ->  ToolBarToggleButtonCheckBoxStyle );

"ToolBar.Button" ->  FButtonStyle(Button)
			.SetNormal ( FSlateNoResource() )
			.SetPressed( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) )
			.SetHovered( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) )
		);

"ToolBar.Button.Normal" -> FSlateNoResource() );
"ToolBar.Button.Pressed" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) );
"ToolBar.Button.Hovered" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) );

"ToolBar.Button.Checked" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) );
"ToolBar.Button.Checked_Hovered" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) );
"ToolBar.Button.Checked_Pressed" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor ) );
	}

	// MenuBar
	{
"Menu.Background" -> FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background.png", FMargin(8.0f/64.0f) ) );
"Menu.Icon" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_tab_toolbar_16px.png", Icon16x16 ) );
"Menu.Expand" -> FSlateImageBrush("{RootSearchDir}/Icons/toolbar_expand_16x.png", Icon16x16) );
"Menu.SubMenuIndicator" -> FSlateImageBrush("{RootSearchDir}/Common/SubmenuArrow.png", Icon8x8 ) );
"Menu.SToolBarComboButtonBlock.Padding" ->  FMargin(4.0f));
"Menu.SToolBarButtonBlock.Padding" ->  FMargin(4.0f));
"Menu.SToolBarCheckComboButtonBlock.Padding" ->  FMargin(4.0f));
"Menu.SToolBarButtonBlock.CheckBox.Padding" ->  FMargin(0.0f) );
"Menu.SToolBarComboButtonBlock.ComboButton.Color" ->  DefaultForeground );

"Menu.Block.IndentedPadding" ->  FMargin( 18.0f, 2.0f, 4.0f, 4.0f ) );
"Menu.Block.Padding" ->  FMargin( 2.0f, 2.0f, 4.0f, 4.0f ) );

"Menu.Separator" -> FSlateBoxBrush("{RootSearchDir}/Old/Button.png", 4.0f/32.0f ) );
"Menu.Separator.Padding" ->  FMargin( 0.5f ) );

"Menu.Label" ->  FTextBlockStyle(NormalText) .SetFont( DefaultFont->Style( "Regular", 9 ) ) );
"Menu.EditableText" ->  FEditableTextBoxStyle(NormalEditableTextBoxStyle) .SetFont( DefaultFont->Style( "Regular", 9 ) ) );
"Menu.Keybinding" ->  FTextBlockStyle(NormalText) .SetFont( DefaultFont->Style( "Regular", 8 ) ) );

"Menu.Heading" ->  FTextBlockStyle(NormalText)
			.SetFont( DefaultFont->Style( "Regular", 8 ) )
			.SetColorAndOpacity( FLinearColor( 0.4f, 0.4, 0.4f, 1.0f ) ) );

		/* Set images for various SCheckBox states associated with menu check box items... */
		const FCheckBoxStyle BasicMenuCheckBoxStyle = FCheckBoxStyle()
			.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox.png", Icon14x14 ) )
			.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14 ) )
			.SetUncheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14, FLinearColor( 0.5f, 0.5f, 0.5f ) ) )
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Checked.png", Icon14x14 ) )
			.SetCheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Checked_Hovered.png", Icon14x14 ) )
			.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Checked_Hovered.png", Icon14x14, FLinearColor( 0.5f, 0.5f, 0.5f ) ) )
			.SetUndeterminedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined.png", Icon14x14 ) )
			.SetUndeterminedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined_Hovered.png", Icon14x14 ) )
			.SetUndeterminedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/CheckBox_Undetermined_Hovered.png", Icon14x14, FLinearColor( 0.5f, 0.5f, 0.5f ) ) );
 
		/* ...and add the new style */
"Menu.CheckBox" ->  BasicMenuCheckBoxStyle );
						
		/* Read-only checkbox that appears next to a menu item */
		/* Set images for various SCheckBox states associated with read-only menu check box items... */
		const FCheckBoxStyle BasicMenuCheckStyle = FCheckBoxStyle()
			.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14 ) )
			.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14 ) )
			.SetUncheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14 ) )
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14 ) )
			.SetCheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14 ) )
			.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14 ) )
			.SetUndeterminedImage( FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14 ) )
			.SetUndeterminedHoveredImage( FSlateNoResource() )
			.SetUndeterminedPressedImage( FSlateNoResource() );

		/* ...and add the new style */
"Menu.Check" ->  BasicMenuCheckStyle );

		/* This radio button is actually just a check box with different images */
		/* Set images for various Menu radio button (SCheckBox) states... */
		const FCheckBoxStyle BasicMenuRadioButtonStyle = FCheckBoxStyle()
			.SetUncheckedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetUncheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetUncheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetCheckedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Selected_16x.png", Icon16x16 ) )
			.SetCheckedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Selected_16x.png", Icon16x16, SelectionColor ) )
			.SetCheckedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor_Pressed ) )
			.SetUndeterminedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16 ) )
			.SetUndeterminedHoveredImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor ) )
			.SetUndeterminedPressedImage( FSlateImageBrush("{RootSearchDir}/Common/RadioButton_Unselected_16x.png", Icon16x16, SelectionColor_Pressed ) );

		/* ...and set new style */
"Menu.RadioButton" ->  BasicMenuRadioButtonStyle );

		/* Create style for "Menu.ToggleButton" widget ... */
		const FCheckBoxStyle MenuToggleButtonCheckBoxStyle = FCheckBoxStyle()
			.SetCheckBoxType( ESlateCheckBoxType::ToggleButton )
			.SetUncheckedImage( FSlateNoResource() )
			.SetUncheckedPressedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) )
			.SetUncheckedHoveredImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) )
			.SetCheckedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) )
			.SetCheckedHoveredImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) )
			.SetCheckedPressedImage( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor ) );
		/* ... and add new style */
"Menu.ToggleButton" ->  MenuToggleButtonCheckBoxStyle );

"Menu.Button" ->  FButtonStyle( NoBorder )
			.SetNormal ( FSlateNoResource() )
			.SetPressed( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) )
			.SetHovered( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) )
			.SetNormalPadding( FMargin(0,1) )
			.SetPressedPadding( FMargin(0,2,0,0) )
		);

"Menu.Button.Checked" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) );
"Menu.Button.Checked_Hovered" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor_Pressed ) );
"Menu.Button.Checked_Pressed" -> FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png",  4.0f/16.0f, SelectionColor ) );

		/* The style of a menu bar button when it has a sub menu open */
"Menu.Button.SubMenuOpen" -> FSlateBorderBrush("{RootSearchDir}/Common/Selection.png", FMargin(4.f/16.f), FLinearColor(0.10f, 0.10f, 0.10f) ) );
	}

	// SExpandableButton defaults...
	{
"ExpandableButton.Background" -> FSlateBoxBrush("{RootSearchDir}/Common/Button.png", 8.0f/32.0f ) );
		
		// Extra padding on the right and bottom to account for image shadow
"ExpandableButton.Padding" ->  FMargin(3.f, 3.f, 6.f, 6.f) );

"ExpandableButton.CloseButton" -> FSlateImageBrush("{RootSearchDir}/Common/ExpansionButton_CloseOverlay.png", Icon16x16) );
	}

	// SBreadcrumbTrail defaults...
	{
"BreadcrumbTrail.Delimiter" -> FSlateImageBrush("{RootSearchDir}/Common/Delimiter.png", Icon16x16 ) );

"BreadcrumbButton" ->  FButtonStyle()
			.SetNormal ( FSlateNoResource() )
			.SetPressed( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor_Pressed ) )
			.SetHovered( FSlateBoxBrush("{RootSearchDir}/Common/RoundedSelection_16x.png", 4.0f/16.0f, SelectionColor ) )
			.SetNormalPadding( FMargin(0,0) )
			.SetPressedPadding( FMargin(0,0) )
			);
	}

	// SWizard defaults
	{
"Wizard.PageTitle" ->  FTextBlockStyle(NormalText)
			.SetFont(DefaultFont->Style("BoldCondensed", 28))
			.SetShadowOffset(FVector2D(1, 1))
			.SetShadowColorAndOpacity(FLinearColor(0, 0, 0, 0.9f))
			);
	}

	// SNotificationList defaults...
	{
"NotificationList.FontBold" ->  DefaultFont->Style( "Bold", 16 ) );
"NotificationList.FontLight" ->  DefaultFont->Style( "Light", 12 ) );
"NotificationList.ItemBackground" -> FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background.png", FMargin(8.0f/64.0f) ) );
"NotificationList.ItemBackground_Border" -> FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background_Inverted_Border_Bold.png", FMargin(8.0f/64.0f) ) );
"NotificationList.ItemBackground_Border_Transparent" -> FSlateBoxBrush("{RootSearchDir}/Old/Notification_Border_Flash.png", FMargin(8.0f/64.0f)));
"NotificationList.SuccessImage" -> FSlateImageBrush("{RootSearchDir}/Icons/notificationlist_success.png", Icon16x16 ) );
"NotificationList.FailImage" -> FSlateImageBrush("{RootSearchDir}/Icons/notificationlist_fail.png", Icon16x16 ) );
"NotificationList.DefaultMessage" -> FSlateImageBrush("{RootSearchDir}/Common/EventMessage_Default.png", Icon40x40 ) );
	}

	// SSeparator defaults...
	{
"Separator" -> FSlateBoxBrush("{RootSearchDir}/Common/Separator.png", 1/4.0f, FLinearColor(1,1,1,0.5f) ) );
	}

	// SHeader defaults...
	{
"Header.Pre" -> FSlateBoxBrush("{RootSearchDir}/Common/Separator.png", FMargin(1/4.0f,0,2/4.0f,0), FLinearColor(1,1,1,0.5f) ) );
"Header.Post" -> FSlateBoxBrush("{RootSearchDir}/Common/Separator.png", FMargin(2/4.0f,0,1/4.0f,0), FLinearColor(1,1,1,0.5f) ) );
	}

	// SDockTab, SDockingTarget, SDockingTabStack defaults...
	{
"Docking.Background" -> FSlateBoxBrush("{RootSearchDir}/Old/Menu_Background.png", FMargin(8.0f/64.0f) ) );
"Docking.Border" -> FSlateBoxBrush("{RootSearchDir}/Common/GroupBorder.png", FMargin(4.0f/16.0f) ) );

"Docking.TabFont" ->  FTextBlockStyle(NormalText)
			.SetFont( DefaultFont->Style( "Regular", 9 ) )
			.SetColorAndOpacity( FLinearColor(0.72f, 0.72f, 0.72f, 1.f) )
			.SetShadowOffset( FVector2D( 1,1 ) )
			.SetShadowColorAndOpacity( FLinearColor::Black )
			);

"Docking.UnhideTabwellButton" ->  FButtonStyle(Button)
			.SetNormal ( FSlateImageBrush("{RootSearchDir}//Docking/ShowTabwellButton_Normal.png", FVector2D(10,10) ) )
			.SetPressed( FSlateImageBrush("{RootSearchDir}//Docking/ShowTabwellButton_Pressed.png", FVector2D(10,10) ) )
			.SetHovered( FSlateImageBrush("{RootSearchDir}//Docking/ShowTabwellButton_Hovered.png", FVector2D(10,10) ) )
			.SetNormalPadding(0)
			.SetPressedPadding(0)
			);

		// Flash using the selection color for consistency with the rest of the UI scheme
		const FSlateColor& TabFlashColor = SelectionColor;

		const FButtonStyle CloseButton = FButtonStyle()
			.SetNormal ( FSlateImageBrush("{RootSearchDir}//Docking/CloseApp_Normal.png", Icon16x16 ) )
			.SetPressed( FSlateImageBrush("{RootSearchDir}//Docking/CloseApp_Pressed.png", Icon16x16 ) )
			.SetHovered( FSlateImageBrush("{RootSearchDir}//Docking/CloseApp_Hovered.png", Icon16x16 ) );


		FLinearColor DockColor_Inactive(FColor(45, 45, 45));
		FLinearColor DockColor_Hovered(FColor(54, 54, 54));
		FLinearColor DockColor_Active(FColor(62, 62, 62));

		// Panel Tab
"Docking.Tab" ->  FDockTabStyle()
			.SetCloseButtonStyle( CloseButton )
			.SetNormalBrush( FSlateBoxBrush("{RootSearchDir}//Docking/Tab_Shape.png", 2.f /8.0f, DockColor_Inactive ) )
			.SetHoveredBrush( FSlateBoxBrush("{RootSearchDir}//Docking/Tab_Shape.png", 2.f /8.0f, DockColor_Hovered ) )
			.SetForegroundBrush( FSlateBoxBrush("{RootSearchDir}//Docking/Tab_Shape.png", 2.f /8.0f, DockColor_Active ) )
			.SetActiveBrush( FSlateBoxBrush("{RootSearchDir}//Docking/Tab_Active.png", 4./8.0f) ) // 
			.SetColorOverlayTabBrush( FSlateBoxBrush("{RootSearchDir}//Docking/Tab_ColorOverlay.png", 4 / 16.0f))
			.SetColorOverlayIconBrush( FSlateBoxBrush("{RootSearchDir}//Docking/Tab_ColorOverlayIcon.png", 4/16.0f ) )
			.SetContentAreaBrush( FSlateColorBrush( DockColor_Active ) )
			.SetTabWellBrush( FSlateNoResource() )
			.SetTabPadding( FMargin(5, 2, 5, 2) )
			.SetOverlapWidth( -1.0f )
			.SetFlashColor( TabFlashColor )
			);

		// App Tab
"Docking.MajorTab" ->  FDockTabStyle()
			.SetCloseButtonStyle( CloseButton )
			.SetNormalBrush( FSlateBoxBrush("{RootSearchDir}//Docking/AppTab_Inactive.png", FMargin(24.0f/64.0f, 4/32.0f) ) )
			.SetActiveBrush( FSlateBoxBrush("{RootSearchDir}//Docking/AppTab_Active.png", FMargin(24.0f/64.0f, 4/32.0f) ) )
			.SetColorOverlayTabBrush(FSlateBoxBrush("{RootSearchDir}//Docking/AppTab_ColorOverlay.png", FMargin(24.0f / 64.0f, 4 / 32.0f)))
			.SetColorOverlayIconBrush( FSlateBoxBrush("{RootSearchDir}//Docking/AppTab_ColorOverlayIcon.png", FMargin(24.0f/64.0f, 4/32.0f) ) )
			.SetForegroundBrush( FSlateBoxBrush("{RootSearchDir}//Docking/AppTab_Foreground.png", FMargin(24.0f/64.0f, 4/32.0f) ) )
			.SetHoveredBrush( FSlateBoxBrush("{RootSearchDir}//Docking/AppTab_Hovered.png", FMargin(24.0f/64.0f, 4/32.0f) ) )
			.SetContentAreaBrush( FSlateBoxBrush("{RootSearchDir}//Docking/AppTabContentArea.png", FMargin(4/16.0f) ) )
			.SetTabWellBrush( FSlateNoResource() )
			.SetTabPadding( FMargin(17, 4, 15, 4) )
			.SetOverlapWidth( 21.0f )
			.SetFlashColor( TabFlashColor )
			);

		// Dock Cross
"Docking.Cross.DockLeft" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f, 0.25f) ) );
"Docking.Cross.DockLeft_Hovered" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f) ) );
"Docking.Cross.DockTop" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f, 0.25f) ) );
"Docking.Cross.DockTop_Hovered" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f) ) );
"Docking.Cross.DockRight" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f, 0.25f) ) );
"Docking.Cross.DockRight_Hovered" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f) ) );
"Docking.Cross.DockBottom" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f, 0.25f) ) );
"Docking.Cross.DockBottom_Hovered" -> FSlateImageBrush("{RootSearchDir}//Docking/OuterDockingIndicator.png", FVector2D(6, 6), FLinearColor(1.0f, 0.35f, 0.0f) ) );
"Docking.Cross.DockCenter" -> FSlateImageBrush("{RootSearchDir}//Docking/DockingIndicator_Center.png", Icon64x64,  FLinearColor(1.0f, 0.35f, 0.0f, 0.25f) ) );
"Docking.Cross.DockCenter_Hovered" -> FSlateImageBrush("{RootSearchDir}//Docking/DockingIndicator_Center.png", Icon64x64,  FLinearColor(1.0f, 0.35f, 0.0f) ) );
		
"Docking.Cross.BorderLeft" -> FSlateNoResource() );
"Docking.Cross.BorderTop" -> FSlateNoResource() );
"Docking.Cross.BorderRight" -> FSlateNoResource() );
"Docking.Cross.BorderBottom" -> FSlateNoResource() );
"Docking.Cross.BorderCenter" -> FSlateNoResource() );

"Docking.Cross.PreviewWindowTint" ->  FLinearColor(1.0f, 0.75f, 0.5f) );
"Docking.Cross.Tint" ->  FLinearColor::White );
"Docking.Cross.HoveredTint" ->  FLinearColor::White );
	}

	// SScrollBox defaults...
	{
"ScrollBox" ->  FScrollBoxStyle()
			.SetTopShadowBrush( FSlateBoxBrush("{RootSearchDir}/Common/ScrollBoxShadowTop.png", FVector2D(16, 8), FMargin(0.5, 1, 0.5, 0) ) )
			.SetBottomShadowBrush(FSlateBoxBrush("{RootSearchDir}/Common/ScrollBoxShadowBottom.png", FVector2D(16, 8), FMargin(0.5, 0, 0.5, 1)))
			.SetLeftShadowBrush(FSlateBoxBrush("{RootSearchDir}/Common/ScrollBoxShadowLeft.png", FVector2D(8, 16), FMargin(1, 0.5, 0, 0.5)))
			.SetRightShadowBrush(FSlateBoxBrush("{RootSearchDir}/Common/ScrollBoxShadowRight.png", FVector2D(8, 16), FMargin(0, 0.5, 1, 0.5)))
			);
	}

	// SScrollBorder defaults...
	{
"ScrollBorder" ->  FScrollBorderStyle()
			.SetTopShadowBrush(FSlateBoxBrush("{RootSearchDir}/Common/ScrollBorderShadowTop.png", FVector2D(16, 8), FMargin(0.5, 1, 0.5, 0)))
			.SetBottomShadowBrush(FSlateBoxBrush("{RootSearchDir}/Common/ScrollBorderShadowBottom.png", FVector2D(16, 8), FMargin(0.5, 0, 0.5, 1)))
			);
	}

	// SWindow defaults...
	{
#if !PLATFORM_MAC
		const FButtonStyle MinimizeButtonStyle = FButtonStyle(Button)
			.SetNormal (FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Minimize_Normal.png", FVector2D(27.0f, 18.0f)))
			.SetHovered(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Minimize_Hovered.png", FVector2D(27.0f, 18.0f)))
			.SetPressed(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Minimize_Pressed.png", FVector2D(27.0f, 18.0f)));

		const FButtonStyle MaximizeButtonStyle = FButtonStyle(Button)
			.SetNormal (FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Maximize_Normal.png", FVector2D(23.0f, 18.0f)))
			.SetHovered(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Maximize_Hovered.png", FVector2D(23.0f, 18.0f)))
			.SetPressed(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Maximize_Pressed.png", FVector2D(23.0f, 18.0f)));

		const FButtonStyle RestoreButtonStyle = FButtonStyle(Button)
			.SetNormal (FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Restore_Normal.png", FVector2D(23.0f, 18)))
			.SetHovered(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Restore_Hovered.png", FVector2D(23.0f, 18)))
			.SetPressed(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Restore_Pressed.png", FVector2D(23.0f, 18)));

		const FButtonStyle CloseButtonStyle = FButtonStyle(Button)
			.SetNormal (FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Close_Normal.png", FVector2D(44.0f, 18.0f)))
			.SetHovered(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Close_Hovered.png", FVector2D(44.0f, 18.0f)))
			.SetPressed(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowButton_Close_Pressed.png", FVector2D(44.0f, 18.0f)));
#endif

		const FTextBlockStyle TitleTextStyle = FTextBlockStyle(NormalText)
			.SetFont(DefaultFont->Style("Regular", 9))
			.SetColorAndOpacity(FLinearColor::White)
			.SetShadowOffset(FVector2D(1.0f, 1.0f))
			.SetShadowColorAndOpacity(FLinearColor::Black);

"Window" ->  FWindowStyle()
#if !PLATFORM_MAC
			.SetMinimizeButtonStyle(MinimizeButtonStyle)
			.SetMaximizeButtonStyle(MaximizeButtonStyle)
			.SetRestoreButtonStyle(RestoreButtonStyle)
			.SetCloseButtonStyle(CloseButtonStyle)
#endif
			.SetTitleTextStyle(TitleTextStyle)
			.SetActiveTitleBrush(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowTitle.png", Icon32x32, FLinearColor(1.0f, 1.0f, 1.0f, 1.0f), ESlateBrushTileType::Horizontal))
			.SetInactiveTitleBrush(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowTitle_Inactive.png", Icon32x32, FLinearColor(1.0f, 1.0f, 1.0f, 1.0f), ESlateBrushTileType::Horizontal))
			.SetFlashTitleBrush(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowTitle_Flashing.png", Icon24x24, FLinearColor(1.0f, 1.0f, 1.0f, 1.0f), ESlateBrushTileType::Horizontal))
			.SetOutlineBrush(FSlateBorderBrush("{RootSearchDir}/Common/Window/WindowOutline.png", FMargin(3.0f / 32.0f)))
			.SetOutlineColor(FLinearColor(0.1f, 0.1f, 0.1f, 1.0f))
			.SetBorderBrush(FSlateBoxBrush("{RootSearchDir}/Common/Window/WindowBorder.png", 0.48f))
			.SetBackgroundBrush(FSlateImageBrush("{RootSearchDir}/Common/Window/WindowBackground.png", FVector2D(74.0f, 74.0f), FLinearColor::White, ESlateBrushTileType::Both))
			.SetChildBackgroundBrush(FSlateImageBrush("{RootSearchDir}/Common/NoiseBackground.png", FVector2D(64.0f, 64.0f), FLinearColor::White, ESlateBrushTileType::Both))
			);
	}

	// STutorialWrapper defaults...
	{
"Tutorials.Border" -> FSlateBoxBrush("{RootSearchDir}/Tutorials/TutorialBorder.png", FVector2D(64.0f, 64.0f), FMargin(25.0f/ 64.0f)));
"Tutorials.Shadow" -> FSlateBoxBrush("{RootSearchDir}/Tutorials/TutorialShadow.png", FVector2D(256.0f, 256.0f), FMargin(114.0f / 256.0f)));
	}

	// Standard Dialog Settings
	{
"StandardDialog.ContentPadding" -> FMargin(16.0f, 3.0f));
"StandardDialog.SlotPadding" -> FMargin(8.0f, 0.0f, 0.0f, 0.0f));
"StandardDialog.MinDesiredSlotWidth" ->  80.0f);
"StandardDialog.MinDesiredSlotHeight" ->  0.0f);
"StandardDialog.LargeFont" ->  DefaultFont->Style("Regular", 11));
	}

	// Widget Reflector Window
	{
"WidgetReflector.TabIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_tab_WidgetReflector_16x.png", Icon16x16));
"WidgetReflector.Icon" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_tab_WidgetReflector_40x.png", Icon40x40));
"WidgetReflector.Icon.Small" -> FSlateImageBrush("{RootSearchDir}/Icons/icon_tab_WidgetReflector_40x.png", Icon20x20));
"WidgetReflector.FocusableCheck" ->  FCheckBoxStyle()
			.SetUncheckedImage(FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14))
			.SetUncheckedHoveredImage(FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14))
			.SetUncheckedPressedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheckBox_Hovered.png", Icon14x14))
			.SetCheckedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14))
			.SetCheckedHoveredImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14))
			.SetCheckedPressedImage(FSlateImageBrush("{RootSearchDir}/Common/SmallCheck.png", Icon14x14))
			.SetUndeterminedImage(FSlateImageBrush("{RootSearchDir}/Icons/Empty_14x.png", Icon14x14))
			.SetUndeterminedHoveredImage(FSlateNoResource())
			.SetUndeterminedPressedImage(FSlateNoResource())
			);
	}

	// Message Log
	{
"MessageLog" ->  FTextBlockStyle(NormalText)
			.SetFont(DefaultFont->Style("Regular", 8))
			.SetShadowOffset(FVector2D::ZeroVector)
		);
"MessageLog.Error" -> FSlateImageBrush("{RootSearchDir}/MessageLog/Log_Error.png", Icon16x16));
"MessageLog.Warning" -> FSlateImageBrush("{RootSearchDir}/MessageLog/Log_Warning.png", Icon16x16));
"MessageLog.Note" -> FSlateImageBrush("{RootSearchDir}/MessageLog/Log_Note.png", Icon16x16));
	}

	// Wizard icons
	{
"Wizard.BackIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/BackIcon.png", Icon8x8));
"Wizard.NextIcon" -> FSlateImageBrush("{RootSearchDir}/Icons/NextIcon.png", Icon8x8));
	}

	// Syntax highlighting
	{
		const FTextBlockStyle SmallMonospacedText = FTextBlockStyle(MonospacedText)
			.SetFont(DefaultFont->Style("Mono", 9));

"SyntaxHighlight.Normal" ->  SmallMonospacedText);
"SyntaxHighlight.Node" ->  FTextBlockStyle(SmallMonospacedText).SetColorAndOpacity(FLinearColor(FColor(0xff006ab4)))); // blue
"SyntaxHighlight.NodeAttributeKey" ->  FTextBlockStyle(SmallMonospacedText).SetColorAndOpacity(FLinearColor(FColor(0xffb40000)))); // red
"SyntaxHighlight.NodeAttribueAssignment" ->  FTextBlockStyle(SmallMonospacedText).SetColorAndOpacity(FLinearColor(FColor(0xffb2b400)))); // yellow
"SyntaxHighlight.NodeAttributeValue" ->  FTextBlockStyle(SmallMonospacedText).SetColorAndOpacity(FLinearColor(FColor(0xffb46100)))); // orange
	}

// other
"DemoRecording.CursorPing" -> FSlateImageBrush("{RootSearchDir}/Common/CursorPing.png", FVector2D(31,31)); // white ring


```