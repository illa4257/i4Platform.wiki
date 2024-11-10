Package [i4Framework.base.components](package-summary)

Class FileChooser
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.components.Component](Component)

[i4Framework.base.components.Container](Container)

[i4Framework.base.components.Window](Window)

i4Framework.base.components.FileChooser

All Implemented Interfaces:

`i4Utils.IDestructor`, `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`

* * *

public class FileChooser extends [Window](Window)

Deprecated.

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Button](Button)`
    
    `[confirm](#confirm)`
    
    Deprecated.
    
    `final [Container](Container)`
    
    `[container](#container)`
    
    Deprecated.
    
    `final [Framework](Framework)`
    
    `[framework](#framework)`
    
    Deprecated.
    
    `final [FrameworkWindow](FrameworkWindow)`
    
    `[frameworkWindow](#frameworkWindow)`
    
    Deprecated.
    
    `final [ScrollPane](ScrollPane)`
    
    `[pane](#pane)`
    
    Deprecated.
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component)
    
    `[endX](Component#endX), [endY](Component#endY), [height](Component#height), [startX](Component#startX), [startY](Component#startY), [width](Component#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[FileChooser](#%3Cinit%3E(i4Framework.base.Framework))([Framework](Framework) framework)`
    
    Deprecated.
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete MethodsDeprecated Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[setCurrentDir](#setCurrentDir(java.io.File))([File](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/File.html) dir)`
    
    Deprecated.
    
    `void`
    
    `[start](#start())()`
    
    Deprecated.
    
    ### Methods inherited from class i4Framework.base.components.[Window](Window)
    
    `[center](Window#center()), [getBackground](Window#getBackground()), [getTitle](Window#getTitle()), [paint](Window#paint(i4Framework.base.Context)), [setBackground](Window#setBackground(i4Framework.base.Color)), [setTitle](Window#setTitle(java.lang.String))`
    
    ### Methods inherited from class i4Framework.base.components.[Container](Container)
    
    `[add](Container#add(i4Framework.base.components.Component)), [clear](Container#clear()), [contains](Container#contains(i4Framework.base.components.Component)), [forEach](Container#forEach(java.util.function.Consumer)), [invokeAll](Container#invokeAll()), [iterator](Container#iterator()), [paintComponents](Container#paintComponents(i4Framework.base.Context)), [remove](Container#remove(i4Framework.base.components.Component)), [spliterator](Container#spliterator())`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component#addLinkNumber()), [decLinkNumber](Component#decLinkNumber()), [fire](Component#fire(i4Framework.base.events.Event)), [fireLater](Component#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component#getLinkNumber()), [getLocker](Component#getLocker()), [invokeAndWait](Component#invokeAndWait(java.lang.Runnable)), [invokeLater](Component#invokeLater(java.lang.Runnable)), [isVisible](Component#isVisible()), [onConstruct](Component#onConstruct()), [onDestruct](Component#onDestruct()), [removeDirectEventListener](Component#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component#removeEventListener(i4Framework.base.EventListener)), [repaint](Component#repaint()), [setEndX](Component#setEndX(i4Framework.base.points.Point)), [setEndY](Component#setEndY(i4Framework.base.points.Point)), [setHeight](Component#setHeight(float)), [setLocation](Component#setLocation(float,float)), [setSize](Component#setSize(float,float)), [setStartX](Component#setStartX(i4Framework.base.points.Point)), [setStartY](Component#setStartY(i4Framework.base.points.Point)), [setVisible](Component#setVisible(boolean)), [setWidth](Component#setWidth(float)), [setX](Component#setX(float)), [setY](Component#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### framework
        
        public final [Framework](Framework) framework
        
        Deprecated.
        
    *   ### frameworkWindow
        
        public final [FrameworkWindow](FrameworkWindow) frameworkWindow
        
        Deprecated.
        
    *   ### confirm
        
        public final [Button](Button) confirm
        
        Deprecated.
        
    *   ### pane
        
        public final [ScrollPane](ScrollPane) pane
        
        Deprecated.
        
    *   ### container
        
        public final [Container](Container) container
        
        Deprecated.
        
    
*   Constructor Details
    -------------------
    
    *   ### FileChooser
        
        public FileChooser([Framework](Framework) framework)
        
        Deprecated.
        
    
*   Method Details
    --------------
    
    *   ### setCurrentDir
        
        public void setCurrentDir([File](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/File.html) dir)
        
        Deprecated.
        
    *   ### start
        
        public void start()
        
        Deprecated.