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
    
    `[add](Container#add), [clear](Container#clear), [contains](Container#contains), [forEach](Container#forEach), [invokeAll](Container#invokeAll), [iterator](Container#iterator), [paintComponents](Container#paintComponents), [remove](Container#remove), [spliterator](Container#spliterator)`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener), [addEventListener](Component#addEventListener), [addLinkNumber](Component#addLinkNumber), [decLinkNumber](Component#decLinkNumber), [fire](Component#fire), [fireLater](Component#fireLater), [getLinkNumber](Component#getLinkNumber), [getLocker](Component#getLocker), [invokeAndWait](Component#invokeAndWait), [invokeLater](Component#invokeLater), [isVisible](Component#isVisible), [onConstruct](Component#onConstruct), [onDestruct](Component#onDestruct), [removeDirectEventListener](Component#removeDirectEventListener), [removeEventListener](Component#removeEventListener), [repaint](Component#repaint), [setEndX](Component#setEndX), [setEndY](Component#setEndY), [setHeight](Component#setHeight), [setLocation](Component#setLocation), [setSize](Component#setSize), [setStartX](Component#setStartX), [setStartY](Component#setStartY), [setVisible](Component#setVisible), [setWidth](Component#setWidth), [setX](Component#setX), [setY](Component#setY)`
    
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
        
        `[paint](Component#paint)` in class `[Component](Component)`