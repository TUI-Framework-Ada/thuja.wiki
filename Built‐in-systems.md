## Legend

"Widget" - An entity with `Widget_Component_T`

"Render" - Edit the contents of a widget's render buffer field

"Draw" - Produce output visible in a terminal window

`*` - Part of the rendering pipeline

## Systems

BufferCopySystem `*`
* Bakes the render buffers of all widgets that are descendants of a widget with `Root_Widget_Component_T` into entities with `Render_Info_Component_T`
* Should be run after all other systems which render

BufferDrawSystem
* Draws the baked render buffers from entities with `Render_Info_Component_T`
* May be in a separate thread from the rendering pipeline
  * If in the same thread as the rendering pipeline, should be run after `DoubleBufferFlagSystem`

CalendarDisplaySystem `*`
* Renders a calendar preview into widgets with `Calendar_Component_T`
* Overwrites background color

ClearWidgetBufferSystem `*`
* Clears the render buffer of each widget
* Should be run at the beginning of the rendering pipeline, before any systems which render

DoubleBufferFlagSystem `*`
* Updates the flag of entities with Render_Info_Component_T to signal that rendering is complete
* Should be run directly after `BufferCopySystem`
  * If `BufferDrawSystem` is in the same thread, should be run directly before it

FlexAlignTextSystem `*`
* Aligns text from widgets with `Text_Component_T` and `Flex_Layout_Component_T` based on flex parameters
* Should be run after `FlexLayoutSystem`, and before `TextRenderSystem`

FlexLayoutSystem `*`
* Updates dimensions of widgets that are children to widgets with `Flex_Layout_Component_T` based on flex parameters
* Does not check for correct execution order for nested flexboxes
* Should be run before `FlexAlignTextSystem`

ProgressBarRenderSystem `*`
* Renders a progress bar into widgets with `Progress_Bar_Component_T`
* Does not overwrite background color if `Background_Color_Component_T` is present

ResetBackbufferSystem
* **Deprecated**, avoid using
* Clears contents of both baked render buffers from entities with `Render_Info_Component_T`
  * Clearing both may bypass update-checking conditionals in `BufferDrawSystem`, which could make further visual output appear corrupted

SelectionSystem
* Changes which widget with `Selectable_Component_T` is selected
* Activates or deactivates which input commands are accepted based on the newly selected widget
* Takes an extra parameter

TabInitSystem
* Establishes a centralized parent widget to allow mass showing/hiding of widgets with `Tab_Page_Component_T`
  * Clears all children from the centralized parent
  * Adds every widget without `Tab_Page_Component_T` and `Root_Widget_Component_T` as a child
  * Adds every widget with `Tab_Page_Component_T` as a child, if the `Tab_Index` field of the component matches the value of `Active_Tab` from entities with `Tab_Manager_Component_T`
* Contains hardcoding, requires an entity with `Tab_Manager_Component_T` and a widget with EID "root" (to be the centralized parent) to exist or else does nothing

TabSwitchSystem
* Updates the `Active_Tab` field of entities with `Tab_Manager_Component_T`, then performs the operations of `TabInitSystem`
* Takes an extra parameter
* Contains the same quirks and requirements as `TabInitSystem`

TerminalResizeSystem `*`
* Runs `Mark_All_Flex_Dirty` to flag all widgets with `Flex_Layout_Component_T` for dimension recalculation by `FlexLayoutSystem` if either of the terminal dimension fields from entities with `Render_Info_Component_T` differ from their previous counterparts
* Does not detect if the size of the terminal window running the application changes, only if the aforementioned dimension fields have been adjusted
* Should be run before `FlexLayoutSystem`

TextRenderSystem `*`
* Renders a provided text block into widgets with `Text_Component_T`
* Text formatting options are uniform over the entire string
* Does not change background color

WidgetBackgroundSystem `*`
* Renders a uniform background color into widgets with `Background_Color_Component_T`
* Overwrites background color

## Sample system execution order

1. TerminalResizeSystem
2. ClearWidgetBufferSystem
3. FlexLayoutSystem
4. FlexAlignTextSystem
5. WidgetBackgroundSystem
6. TextRenderSystem
7. ProgressBarRenderSystem
8. CalendarDisplaySystem
9. BufferCopySystem
10. DoubleBufferFlagSystem
11. BufferDrawSystem