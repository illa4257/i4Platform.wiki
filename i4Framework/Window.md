Package [i4Framework.base.components](package-summary)

Class Window
============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.components.Component](Component)

[i4Framework.base.components.Container](Container)

i4Framework.base.components.Window

All Implemented Interfaces:

`i4Utils.IDestructor`, `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`

Direct Known Subclasses:

`[FileChooser](FileChooser)`

* * *

public class Window extends [Container](Container)

*   Field Summary
    -------------
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component)
    
    `[endX](Component#endX), [endY](Component#endY), [height](Component#height), [startX](Component#startX), [startY](Component#startY), [width](Component#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Window](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[center](#center())()`
    
    `[Color](Color)`
    
    `[getBackground](#getBackground())()`
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[getTitle](#getTitle())()`
    
    `void`
    
    `[paint](#paint(i4Framework.base.Context))([Context](Context) context)`
    
    `void`
    
    `[setBackground](#setBackground(i4Framework.base.Color))([Color](Color) newColor)`
    
    `void`
    
    `[setTitle](#setTitle(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) newTitle)`
    
    ### Methods inherited from class i4Framework.base.components.[Container](Container)
    
    `[add](Container#add(i4Framework.base.components.Component)), [clear](Container#clear()), [contains](Container#contains(i4Framework.base.components.Component)), [forEach](Container#forEach(java.util.function.Consumer)), [invokeAll](Container#invokeAll()), [iterator](Container#iterator()), [paintComponents](Container#paintComponents(i4Framework.base.Context)), [remove](Container#remove(i4Framework.base.components.Component)), [spliterator](Container#spliterator())`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component#addLinkNumber()), [decLinkNumber](Component#decLinkNumber()), [fire](Component#fire(i4Framework.base.events.Event)), [fireLater](Component#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component#getLinkNumber()), [getLocker](Component#getLocker()), [invokeAndWait](Component#invokeAndWait(java.lang.Runnable)), [invokeLater](Component#invokeLater(java.lang.Runnable)), [isVisible](Component#isVisible()), [onConstruct](Component#onConstruct()), [onDestruct](Component#onDestruct()), [removeDirectEventListener](Component#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component#removeEventListener(i4Framework.base.EventListener)), [repaint](Component#repaint()), [setEndX](Component#setEndX(i4Framework.base.points.Point)), [setEndY](Component#setEndY(i4Framework.base.points.Point)), [setHeight](Component#setHeight(float)), [setLocation](Component#setLocation(float,float)), [setSize](Component#setSize(float,float)), [setStartX](Component#setStartX(i4Framework.base.points.Point)), [setStartY](Component#setStartY(i4Framework.base.points.Point)), [setVisible](Component#setVisible(boolean)), [setWidth](Component#setWidth(float)), [setX](Component#setX(float)), [setY](Component#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### Window
        
        public Window()
        
    
*   Method Details
    --------------
    
    *   ### center
        
        public void center()
        
    *   ### setBackground
        
        public void setBackground([Color](Color) newColor)
        
    *   ### getBackground
        
        public [Color](Color) getBackground()
        
    *   ### setTitle
        
        public void setTitle([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) newTitle)
        
    *   ### getTitle
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) getTitle()
        
    *   ### paint
        
        public void paint([Context](Context) context)
        
        Overrides:
        
        `[paint](Component#paint(i4Framework.base.Context))` in class `[Component](Component)`