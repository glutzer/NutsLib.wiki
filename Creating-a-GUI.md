GUIs can be made from extending the Gui class and implementing the PopulateWidgets method.

Creating a widget and adding it with AddWidget will add it as a top level widget. In this case the parent is null. All widgets are removed and disposed before PopulateWidgets is called.

Creating a widget with a non-null parent will automatically add it as a child.

Widgets have built in bounds for them to position based on their parent.

# Position and size
A widgets position and size can be set with one of the many Fixed() and Percent() methods. The x, y, width, and height can have either a fixed or percent value. The fixed position will not be dependent on the current GUI scale (1x-4x), but the size will be multiplied by it.