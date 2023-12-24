# Overview

`SWidget` - an abstract widget base class. The base of the Slate Widget hierarchy.

`TSharedFromThis<SWidget>`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->

`FSlateControlledConstruction` -> [`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget)

# Slate Arguments

_No arguments_. But some common arguments are always declared by using `SLATE_BEGIN_ARGS` (`FArguments` inner class created by the macro derives from `FSlateBaseNamedArgs`). These arguments are used in `SWidget::SWidgetConstruct` to initialize respective properties of `SWidget`

These arguments are:

* `ToolTipText` - `FText`. TBD

* `ToolTip` - `TSharedPtr<IToolTip>`. TBD

* `Cursor` - `EMouseCursor::Type`. TBD

* `IsEnabled` - `bool`. TBD

* `Visibility` - `EVisibility`. TBD

* `RenderOpacity` - `float`. TBD

* `ForceVolatile` - `bool`. TBD

* `Clipping` - [`EWidgetClipping`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/EWidgetClipping). The rules for clipping of contents of this widget.

* `FlowDirectionPreference` - `EWidgetClipping`. TBD

* `RenderTransform` - `FSlateRenderTransform`. TBD

* `RenderTransformPivot` - `FVector2D`. TBD

* `Tag` - `FName`. TBD

* `AccessibleParams` - `FAccessibleWidgetData`. TBD

* `AccessibleText` - `FText`. TBD

# Key Capabilities

TBD