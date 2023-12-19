`NOTE:` Most of this info is from `DeclarativeSyntaxSupport.h`

## Start/finish

* `SLATE_BEGIN_ARGS(WidgetType)` - designates the start of Slate Arguments declaration.

`NOTE:` This basically defines an inner to the widget C++ struct called `FArguments` which contains the declaration of all the arguments.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Needs to be followed by the `FArgument` constructor body (in trivial cases just `{}`) and optionally initialization list 

Usage:
```
SLATE_BEGIN_ARGS( SMyWidget )
           , _PreferredWidth( 150.0f )
           , _ForegroundColor( FLinearColor::White )
           {}
```

* `SLATE_END_ARGS()` - this is just a closing bracket `};` for the FArguments struct declaration


## Slate Arguments

* `SLATE_ARGUMENT(ArgType, ArgName)` - declares a slate argument. An **argument** can only be a **value**

Usage:
```
SNew(SomeWidget)
    .ArgName(value)
```

* `SLATE_ARGUMENT_DEFAULT(ArgType, ArgName)` - same as `SLATE_ARGUMENT` but you can specify the default value

Usage:
```
SNew(SomeWidget)
    .ArgName(value) { defaultValue };
    // or 
    .ArgName(value) = defaultValue;
```

* `SLATE_ATTRIBUTE(AttrType, AttrName)` - declares a slate attribute. An **attribute** can be a **value** or a **function** returning AttrType

Usage:
```
SNew(SomeWidget)
    .AttrName(value)

// TODO: usage for function
```

* `SLATE_STYLE_ARGUMENT(ArgType, ArgName)` - TBD

* `SLATE_EVENT` - TBD

* `SLATE_PRIVATE_ARGUMENT_VARIABLE` - TBD

* `SLATE_PRIVATE_ARGUMENT_FUNCTION` - TBD

* `SLATE_PRIVATE_ATTRIBUTE_VARIABLE` - TBD

* `SLATE_PRIVATE_ATTRIBUTE_FUNCTION` - TBD

## Slot Support

* `SLATE_SUPPORTS_SLOT(SlotType)` - TBD

* `SLATE_SUPPORTS_SLOT_WITH_ARGS(SlotType)` - TBD

* `SLATE_NAMED_SLOT` - declares a named slot so that we can do something like this:

```
SNew(ContainerWidget)
    .SomeContentArea()
    [
        // Child widgets go here
    ]
```

* `SLATE_DEFAULT_SLOT` - same as `SLATE_NAMED_SLOT` but we can omit the slot name and just use `[]` on the `SNew` result itself:

```
SNew(ContainerWidget)
    [
        // Child widgets go here
    ]
```