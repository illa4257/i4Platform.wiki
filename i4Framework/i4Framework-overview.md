Hierarchy For All Packages
==========================

Package Hierarchies:

*   [i4Framework.base](package-tree),
*   [i4Framework.base.components](package-tree),
*   [i4Framework.base.events](package-tree),
*   [i4Framework.base.events.components](package-tree),
*   [i4Framework.base.events.input](package-tree),
*   [i4Framework.base.events.window](package-tree),
*   [i4Framework.base.points](package-tree)

Class Hierarchy
---------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    *   i4Framework.base.[ATexture](ATexture)
    *   i4Framework.base.[Color](Color)
    *   i4Framework.base.components.[Component](Component) (implements i4Utils.IDestructor)
        *   i4Framework.base.components.[Button](Button)
        *   i4Framework.base.components.[Container](Container) (implements java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<T>)
            *   i4Framework.base.components.[Panel](Panel)
            *   i4Framework.base.components.[ScrollPane](ScrollPane)
            *   i4Framework.base.components.[Window](Window)
                *   i4Framework.base.components.[FileChooser](FileChooser)
        *   i4Framework.base.components.[Label](Label)
        *   i4Framework.base.components.[ScrollBar](ScrollBar)
    *   i4Framework.base.events.[Event](Event)
        *   i4Framework.base.events.input.[ActionEvent](ActionEvent)
        *   i4Framework.base.events.components.[AddComponentEvent](AddComponentEvent)
        *   i4Framework.base.events.input.[MouseScrollEvent](MouseScrollEvent)
        *   i4Framework.base.events.components.[RemoveComponentEvent](RemoveComponentEvent)
        *   i4Framework.base.components.[ScrollBar.ScrollEvent](ScrollBar.ScrollEvent)
        *   i4Framework.base.events.[SingleEvent](SingleEvent)
            *   i4Framework.base.events.window.[CenterWindowEvent](CenterWindowEvent)
            *   i4Framework.base.events.window.[ChangeBackgroundEvent](ChangeBackgroundEvent)
            *   i4Framework.base.events.components.[ChangePointEvent](ChangePointEvent)
            *   i4Framework.base.events.components.[ChangeTextEvent](ChangeTextEvent)
            *   i4Framework.base.events.components.[RecalculateEvent](RecalculateEvent)
            *   i4Framework.base.events.components.[RepaintEvent](RepaintEvent)
            *   i4Framework.base.events.[VisibleEvent](VisibleEvent)
    *   i4Framework.base.[Framework](Framework)
    *   i4Framework.base.points.[Point](Point) (implements i4Utils.IDestructor)
        *   i4Framework.base.points.[PointAttach](PointAttach)
        *   i4Framework.base.points.[PointSet](PointSet)
        *   i4Framework.base.points.[PointSubtract](PointSubtract)
    *   i4Framework.base.[Vector2D](Vector2D)

Interface Hierarchy
-------------------

*   i4Framework.base.[Context](Context)
*   i4Framework.base.[EventListener](EventListener)<T>
*   i4Framework.base.[FrameworkWindow](FrameworkWindow)

Enum Class Hierarchy
--------------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    *   java.lang.[Enum](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Enum.html)<E> (implements java.lang.[Comparable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html)<T>, java.lang.constant.[Constable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/constant/Constable.html), java.io.[Serializable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Serializable.html))
        *   i4Framework.base.[HorizontalAlign](HorizontalAlign)
        *   i4Framework.base.[Orientation](Orientation)
        *   i4Framework.base.[Unit](Unit)