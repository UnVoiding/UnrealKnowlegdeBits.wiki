# Overview

`SWidget` - an abstract widget base class. The base of the Slate Widget hierarchy.

`TSharedFromThis<SWidget>`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->

`FSlateControlledConstruction` -> [`SWidget`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/SWidget)

# Slate Arguments

_No arguments_. But some common arguments are always declared by using `SLATE_BEGIN_ARGS` (`FArguments` inner class created by the macro derives from `FSlateBaseNamedArgs`). These arguments are used in `SWidget::SWidgetConstruct` to initialize respective properties of `SWidget`

These arguments are:

* `ToolTipText` - `FText`. The tooltip is shown at the cursor position when the mouse is hovered over the widget. By default, it is shown in a small white window.

* `ToolTip` - `TSharedPtr<IToolTip>`. This allows to set a `IToolTip` derived class such as `SToolTip` as a widget for displaying the tooltip.

* `Cursor` - `EMouseCursor::Type`. The cursor to use when hovering over this widget. The number of cursors is predefined and limited. But you can associate one of the cursors from the enum to a Widget Blueprint in Project Settings (Edit -> Project Settings -> Software Cursors). This allows to substitute a specific type of cursor from for example `EMouseCursor::Default` or `EMouseCursor::Hand` to a user-specified Widget Blueprint.

* `IsEnabled` - `bool`. Is this Widget enabled? This means that the disabled widget will be visible with a special darkening effect and will be NOT interactable.

* `Visibility` - [`EVisibility`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/EVisibility). Manages this widget's visibility and hit-test-ability

* `RenderOpacity` - `float`. Regulates the opacity of this widget and its children.

* `ForceVolatile` - `bool`. Should this widget always appear as volatile for any layout caching host widget.  A volatile widget's geometry and layout data will never be cached, and neither will any children.

* `Clipping` - [`EWidgetClipping`](https://github.com/UnVoiding/UnrealKnowlegdeBits/wiki/EWidgetClipping). The rules for clipping of contents of this widget.

* `FlowDirectionPreference` - `EWidgetClipping`. TBD

* `RenderTransform` - `FSlateRenderTransform`. Additional render transform can be applied after the layouting of the widget. Render transformations do not affect the layouting of the widget in any way. The widgets can be translated, rotated, scaled, and sheared. All the transformations happen around the `RenderTransformPivot`.

* `RenderTransformPivot` - `FVector2D`. The pivot to apply `RenderTransform` around.

* `Tag` - `FName`. A single tag can be associated with the SWidget

* `AccessibleParams` - `FAccessibleWidgetData`. TBD

* `AccessibleText` - `FText`. TBD

# Key Capabilities

TBD