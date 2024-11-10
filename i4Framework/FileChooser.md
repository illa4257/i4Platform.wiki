Package [i4Framework.base.components](package-summary.html)

Class FileChooser
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.components.Component](Component.html "class in i4Framework.base.components")

[i4Framework.base.components.Container](Container.html "class in i4Framework.base.components")

[i4Framework.base.components.Window](Window.html "class in i4Framework.base.components")

i4Framework.base.components.FileChooser

All Implemented Interfaces:

`i4Utils.IDestructor`, `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[Component](Component.html "class in i4Framework.base.components")>`

* * *

public class FileChooser extends [Window](Window.html "class in i4Framework.base.components")

Deprecated.

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Button](Button.html "class in i4Framework.base.components")`
    
    `[confirm](#confirm)`
    
    Deprecated.
    
    `final [Container](Container.html "class in i4Framework.base.components")`
    
    `[container](#container)`
    
    Deprecated.
    
    `final [Framework](../Framework.html "class in i4Framework.base")`
    
    `[framework](#framework)`
    
    Deprecated.
    
    `final [FrameworkWindow](../FrameworkWindow.html "interface in i4Framework.base")`
    
    `[frameworkWindow](#frameworkWindow)`
    
    Deprecated.
    
    `final [ScrollPane](ScrollPane.html "class in i4Framework.base.components")`
    
    `[pane](#pane)`
    
    Deprecated.
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component.html "class in i4Framework.base.components")
    
    `[endX](Component.html#endX), [endY](Component.html#endY), [height](Component.html#height), [startX](Component.html#startX), [startY](Component.html#startY), [width](Component.html#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[FileChooser](#%3Cinit%3E(i4Framework.base.Framework))([Framework](../Framework.html "class in i4Framework.base") framework)`
    
    Deprecated.
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete MethodsDeprecated Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[setCurrentDir](#setCurrentDir(java.io.File))([File](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/File.html "class or interface in java.io") dir)`
    
    Deprecated.
    
    `void`
    
    `[start](#start())()`
    
    Deprecated.
    
    ### Methods inherited from class i4Framework.base.components.[Window](Window.html "class in i4Framework.base.components")
    
    `[center](Window.html#center()), [getBackground](Window.html#getBackground()), [getTitle](Window.html#getTitle()), [paint](Window.html#paint(i4Framework.base.Context)), [setBackground](Window.html#setBackground(i4Framework.base.Color)), [setTitle](Window.html#setTitle(java.lang.String))`
    
    ### Methods inherited from class i4Framework.base.components.[Container](Container.html "class in i4Framework.base.components")
    
    `[add](Container.html#add(i4Framework.base.components.Component)), [clear](Container.html#clear()), [contains](Container.html#contains(i4Framework.base.components.Component)), [forEach](Container.html#forEach(java.util.function.Consumer)), [invokeAll](Container.html#invokeAll()), [iterator](Container.html#iterator()), [paintComponents](Container.html#paintComponents(i4Framework.base.Context)), [remove](Container.html#remove(i4Framework.base.components.Component)), [spliterator](Container.html#spliterator())`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component.html "class in i4Framework.base.components")
    
    `[addDirectEventListener](Component.html#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component.html#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component.html#addLinkNumber()), [decLinkNumber](Component.html#decLinkNumber()), [fire](Component.html#fire(i4Framework.base.events.Event)), [fireLater](Component.html#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component.html#getLinkNumber()), [getLocker](Component.html#getLocker()), [invokeAndWait](Component.html#invokeAndWait(java.lang.Runnable)), [invokeLater](Component.html#invokeLater(java.lang.Runnable)), [isVisible](Component.html#isVisible()), [onConstruct](Component.html#onConstruct()), [onDestruct](Component.html#onDestruct()), [removeDirectEventListener](Component.html#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component.html#removeEventListener(i4Framework.base.EventListener)), [repaint](Component.html#repaint()), [setEndX](Component.html#setEndX(i4Framework.base.points.Point)), [setEndY](Component.html#setEndY(i4Framework.base.points.Point)), [setHeight](Component.html#setHeight(float)), [setLocation](Component.html#setLocation(float,float)), [setSize](Component.html#setSize(float,float)), [setStartX](Component.html#setStartX(i4Framework.base.points.Point)), [setStartY](Component.html#setStartY(i4Framework.base.points.Point)), [setVisible](Component.html#setVisible(boolean)), [setWidth](Component.html#setWidth(float)), [setX](Component.html#setX(float)), [setY](Component.html#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### framework
        
        public final [Framework](../Framework.html "class in i4Framework.base") framework
        
        Deprecated.
        
    *   ### frameworkWindow
        
        public final [FrameworkWindow](../FrameworkWindow.html "interface in i4Framework.base") frameworkWindow
        
        Deprecated.
        
    *   ### confirm
        
        public final [Button](Button.html "class in i4Framework.base.components") confirm
        
        Deprecated.
        
    *   ### pane
        
        public final [ScrollPane](ScrollPane.html "class in i4Framework.base.components") pane
        
        Deprecated.
        
    *   ### container
        
        public final [Container](Container.html "class in i4Framework.base.components") container
        
        Deprecated.
        
    
*   Constructor Details
    -------------------
    
    *   ### FileChooser
        
        public FileChooser([Framework](../Framework.html "class in i4Framework.base") framework)
        
        Deprecated.
        
    
*   Method Details
    --------------
    
    *   ### setCurrentDir
        
        public void setCurrentDir([File](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/File.html "class or interface in java.io") dir)
        
        Deprecated.
        
    *   ### start
        
        public void start()
        
        Deprecated.