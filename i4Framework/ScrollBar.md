Package [i4Framework.base.components](package-summary)

Class ScrollBar
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.components.Component](Component)

i4Framework.base.components.ScrollBar

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class ScrollBar extends [Component](Component)

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static class`
    
    `[ScrollBar.ScrollEvent](ScrollBar.ScrollEvent)`
    
*   Field Summary
    -------------
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component)
    
    `[endX](Component#endX), [endY](Component#endY), [height](Component#height), [startX](Component#startX), [startY](Component#startY), [width](Component#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ScrollBar](#%3Cinit%3E())()`
    
    `[ScrollBar](#%3Cinit%3E(i4Framework.base.Orientation))([Orientation](Orientation) orientation)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `int`
    
    `[getMax](#getMax())()`
    
    `int`
    
    `[getMin](#getMin())()`
    
    `int`
    
    `[getScroll](#getScroll())()`
    
    `void`
    
    `[paint](#paint(i4Framework.base.Context))([Context](Context) ctx)`
    
    `void`
    
    `[setMax](#setMax(int))(int newValue)`
    
    `void`
    
    `[setMin](#setMin(int))(int newValue)`
    
    `void`
    
    `[setScroll](#setScroll(int))(int newValue)`
    
    `void`
    
    `[setUnitIncrement](#setUnitIncrement(int))(int newValue)`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener), [addEventListener](Component#addEventListener), [addLinkNumber](Component#addLinkNumber), [decLinkNumber](Component#decLinkNumber), [fire](Component#fire), [fireLater](Component#fireLater), [getLinkNumber](Component#getLinkNumber), [getLocker](Component#getLocker), [invokeAll](Component#invokeAll), [invokeAndWait](Component#invokeAndWait), [invokeLater](Component#invokeLater), [isVisible](Component#isVisible), [onConstruct](Component#onConstruct), [onDestruct](Component#onDestruct), [removeDirectEventListener](Component#removeDirectEventListener), [removeEventListener](Component#removeEventListener), [repaint](Component#repaint), [setEndX](Component#setEndX), [setEndY](Component#setEndY), [setHeight](Component#setHeight), [setLocation](Component#setLocation), [setSize](Component#setSize), [setStartX](Component#setStartX), [setStartY](Component#setStartY), [setVisible](Component#setVisible), [setWidth](Component#setWidth), [setX](Component#setX), [setY](Component#setY)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### ScrollBar
        
        public ScrollBar()
        
    *   ### ScrollBar
        
        public ScrollBar([Orientation](Orientation) orientation)
        
    
*   Method Details
    --------------
    
    *   ### setUnitIncrement
        
        public void setUnitIncrement(int newValue)
        
    *   ### getMin
        
        public int getMin()
        
    *   ### getMax
        
        public int getMax()
        
    *   ### getScroll
        
        public int getScroll()
        
    *   ### setMin
        
        public void setMin(int newValue)
        
    *   ### setMax
        
        public void setMax(int newValue)
        
    *   ### setScroll
        
        public void setScroll(int newValue)
        
    *   ### paint
        
        public void paint([Context](Context) ctx)
        
        Overrides:
        
        `[paint](Component#paint)` in class `[Component](Component)`