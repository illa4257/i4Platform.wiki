Hierarchy For All Packages
==========================

Package Hierarchies:

*   [i4Framework.base](i4Framework/base/package-tree.html),
*   [i4Framework.base.components](i4Framework/base/components/package-tree.html),
*   [i4Framework.base.events](i4Framework/base/events/package-tree.html),
*   [i4Framework.base.events.components](i4Framework/base/events/components/package-tree.html),
*   [i4Framework.base.events.input](i4Framework/base/events/input/package-tree.html),
*   [i4Framework.base.events.window](i4Framework/base/events/window/package-tree.html),
*   [i4Framework.base.points](i4Framework/base/points/package-tree.html)

Class Hierarchy
---------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    *   i4Framework.base.[ATexture](i4Framework/base/ATexture.html "class in i4Framework.base")
    *   i4Framework.base.[Color](i4Framework/base/Color.html "class in i4Framework.base")
    *   i4Framework.base.components.[Component](i4Framework/base/components/Component.html "class in i4Framework.base.components") (implements i4Utils.IDestructor)
        *   i4Framework.base.components.[Button](i4Framework/base/components/Button.html "class in i4Framework.base.components")
        *   i4Framework.base.components.[Container](i4Framework/base/components/Container.html "class in i4Framework.base.components") (implements java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<T>)
            *   i4Framework.base.components.[Panel](i4Framework/base/components/Panel.html "class in i4Framework.base.components")
            *   i4Framework.base.components.[ScrollPane](i4Framework/base/components/ScrollPane.html "class in i4Framework.base.components")
            *   i4Framework.base.components.[Window](i4Framework/base/components/Window.html "class in i4Framework.base.components")
                *   i4Framework.base.components.[FileChooser](i4Framework/base/components/FileChooser.html "class in i4Framework.base.components")
        *   i4Framework.base.components.[Label](i4Framework/base/components/Label.html "class in i4Framework.base.components")
        *   i4Framework.base.components.[ScrollBar](i4Framework/base/components/ScrollBar.html "class in i4Framework.base.components")
    *   i4Framework.base.events.[Event](i4Framework/base/events/Event.html "class in i4Framework.base.events")
        *   i4Framework.base.events.input.[ActionEvent](i4Framework/base/events/input/ActionEvent.html "class in i4Framework.base.events.input")
        *   i4Framework.base.events.components.[AddComponentEvent](i4Framework/base/events/components/AddComponentEvent.html "class in i4Framework.base.events.components")
        *   i4Framework.base.events.input.[MouseScrollEvent](i4Framework/base/events/input/MouseScrollEvent.html "class in i4Framework.base.events.input")
        *   i4Framework.base.events.components.[RemoveComponentEvent](i4Framework/base/events/components/RemoveComponentEvent.html "class in i4Framework.base.events.components")
        *   i4Framework.base.components.[ScrollBar.ScrollEvent](i4Framework/base/components/ScrollBar.ScrollEvent.html "class in i4Framework.base.components")
        *   i4Framework.base.events.[SingleEvent](i4Framework/base/events/SingleEvent.html "class in i4Framework.base.events")
            *   i4Framework.base.events.window.[CenterWindowEvent](i4Framework/base/events/window/CenterWindowEvent.html "class in i4Framework.base.events.window")
            *   i4Framework.base.events.window.[ChangeBackgroundEvent](i4Framework/base/events/window/ChangeBackgroundEvent.html "class in i4Framework.base.events.window")
            *   i4Framework.base.events.components.[ChangePointEvent](i4Framework/base/events/components/ChangePointEvent.html "class in i4Framework.base.events.components")
            *   i4Framework.base.events.components.[ChangeTextEvent](i4Framework/base/events/components/ChangeTextEvent.html "class in i4Framework.base.events.components")
            *   i4Framework.base.events.components.[RecalculateEvent](i4Framework/base/events/components/RecalculateEvent.html "class in i4Framework.base.events.components")
            *   i4Framework.base.events.components.[RepaintEvent](i4Framework/base/events/components/RepaintEvent.html "class in i4Framework.base.events.components")
            *   i4Framework.base.events.[VisibleEvent](i4Framework/base/events/VisibleEvent.html "class in i4Framework.base.events")
    *   i4Framework.base.[Framework](i4Framework/base/Framework.html "class in i4Framework.base")
    *   i4Framework.base.points.[Point](i4Framework/base/points/Point.html "class in i4Framework.base.points") (implements i4Utils.IDestructor)
        *   i4Framework.base.points.[PointAttach](i4Framework/base/points/PointAttach.html "class in i4Framework.base.points")
        *   i4Framework.base.points.[PointSet](i4Framework/base/points/PointSet.html "class in i4Framework.base.points")
        *   i4Framework.base.points.[PointSubtract](i4Framework/base/points/PointSubtract.html "class in i4Framework.base.points")
    *   i4Framework.base.[Vector2D](i4Framework/base/Vector2D.html "class in i4Framework.base")

Interface Hierarchy
-------------------

*   i4Framework.base.[Context](i4Framework/base/Context.html "interface in i4Framework.base")
*   i4Framework.base.[EventListener](i4Framework/base/EventListener.html "interface in i4Framework.base")<T>
*   i4Framework.base.[FrameworkWindow](i4Framework/base/FrameworkWindow.html "interface in i4Framework.base")

Enum Class Hierarchy
--------------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    *   java.lang.[Enum](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang")<E> (implements java.lang.[Comparable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html "class or interface in java.lang")<T>, java.lang.constant.[Constable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/constant/Constable.html "class or interface in java.lang.constant"), java.io.[Serializable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Serializable.html "class or interface in java.io"))
        *   i4Framework.base.[HorizontalAlign](i4Framework/base/HorizontalAlign.html "enum class in i4Framework.base")
        *   i4Framework.base.[Orientation](i4Framework/base/Orientation.html "enum class in i4Framework.base")
        *   i4Framework.base.[Unit](i4Framework/base/Unit.html "enum class in i4Framework.base")