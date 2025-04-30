New widgets can be created by extending the Widget class, or one of the base classes provided, like the scroll bar.

They do not have events by default, override the RegisterEvents class to subscribe to things like mouse clicks. Events will be registered in the widget registration order.

If you want a widget to position above other widgets, override the widget priority and set it to be higher (for things like dropdowns).

# Rendering
All widgets have a OnRender override. A base GUI shader is provided and set to be used. Methods for rendering GUI elements can be found in the static RenderTools class, such as RenderQuad or RenderNineSlice. The shader has uniforms such as color that can be set. A texture typically needs to be bound to the shader first, unless the render method takes one.