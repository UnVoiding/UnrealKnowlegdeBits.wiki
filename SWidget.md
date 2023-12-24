# Overview

`SWidget` - an abstract widget base class. The base of the Slate Widget hierarchy.

`SWidget` -> `SCompoundWidget` -> `SSpniBox<NumericType>`

# Slate Arguments

_No arguments_. But some common arguments are always declared by using `SLATE_BEGIN_ARGS` (`FArguments` created by the macro derives from `FSlateBaseNamedArgs`). These arguments are used in `SWidget::Construct` to initialize respective properties of `SWidget`

These arguments are:

* `ToolTipText` - `FText`. TBD

* `ToolTip` - `TSharedPtr<IToolTip>`. 

* `Cursor` - `EMouseCursor::Type`

* `IsEnabled` - `bool`

* `Visibility` - `EVisibility`

* `RenderOpacity` - `float`

* `ForceVolatile` - `bool`

* `Clipping` - [`EWidgetClipping`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/EWidgetClipping). The rules for clipping of contents of this widget.

* `FlowDirectionPreference` - `EWidgetClipping`

* `RenderTransform` - `FSlateRenderTransform`

* `RenderTransformPivot` - `FVector2D`

* `Tag` - `FName`

* `AccessibleParams` - `FAccessibleWidgetData`

* `AccessibleText` - `FText`

# Key Capabilities

TBD