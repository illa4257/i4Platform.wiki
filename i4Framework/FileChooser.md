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
    
    `[center](Window#center), [getBackground](Window#getBackground), [getTitle](Window#getTitle), [paint](Window#paint), [setBackground](Window#setBackground), [setTitle](Window#setTitle)`
    
    ### Methods inherited from class i4Framework.base.components.[Container](Container)
    
    `[add](Container#add), [clear](Container#clear), [contains](Container#contains), [forEach](Container#forEach), [invokeAll](Container#invokeAll), [iterator](Container#iterator), [paintComponents](Container#paintComponents), [remove](Container#remove), [spliterator](Container#spliterator)`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener), [addEventListener](Component#addEventListener), [addLinkNumber](Component#addLinkNumber), [decLinkNumber](Component#decLinkNumber), [fire](Component#fire), [fireLater](Component#fireLater), [getLinkNumber](Component#getLinkNumber), [getLocker](Component#getLocker), [invokeAndWait](Component#invokeAndWait), [invokeLater](Component#invokeLater), [isVisible](Component#isVisible), [onConstruct](Component#onConstruct), [onDestruct](Component#onDestruct), [removeDirectEventListener](Component#removeDirectEventListener), [removeEventListener](Component#removeEventListener), [repaint](Component#repaint), [setEndX](Component#setEndX), [setEndY](Component#setEndY), [setHeight](Component#setHeight), [setLocation](Component#setLocation), [setSize](Component#setSize), [setStartX](Component#setStartX), [setStartY](Component#setStartY), [setVisible](Component#setVisible), [setWidth](Component#setWidth), [setX](Component#setX), [setY](Component#setY)`
    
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