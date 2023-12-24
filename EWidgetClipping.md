This enum controls the clipping of widgets in Slate. By default, all `SWidget`s do not need to clip their children.

NOTE: You should use this wisely, as Slate can not batch across clipping areas, so if widget A and widget B are set to `EWidgetClipping::Yes`, no drawing that happens inside their widget trees will ever be batched together, adding additional GPU overhead.

`EWidgetClipping`
* `Inherit` - A little bit confusing name. This widget **does NOT clip** children, **it** and **all children** inherit the clipping area of the last widget that clipped.
* `ClipToBounds` - This widget clips content within the bounds of this widget.  It intersects those bounds with any previous clipping area.
* `ClipToBoundsWithoutIntersecting` - This widget clips to its bounds.  It does NOT intersect with any existing clipping geometry, it pushes a new clipping state. Effectively allowing it to render outside the bounds of hierarchy that does clip.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NOTE: This will NOT allow you to ignore the clipping zone that is set to [Yes - Always].
* `ClipToBoundsAlways` - This widget clips to its bounds.  It intersects those bounds with any previous clipping area.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NOTE: This clipping area can NOT be ignored, it will always clip children. Useful for hard barriers in the UI where you never want animations or other effects to break this region.

* `OnDemand` - This widget clips to its bounds when its Desired Size is larger than the allocated geometry the widget is given. If that occurs, it works like [Yes].

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NOTE: This mode was primarily added for Text, which is often placed into containers that eventually are resized to not be able to support the length of the text.  So rather than needing to tag every container that could contain text with [Yes], which would result in almost no batching, this mode was added to dynamically adjust the clipping if needed.  The reason not every panel is set to `OnDemand`, is because not every panel returns a Desired Size that matches what it plans to render at.