Package [i4Framework.base.components](package-summary.html)

Class ScrollBar
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.components.Component](Component.html "class in i4Framework.base.components")

i4Framework.base.components.ScrollBar

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class ScrollBar extends [Component](Component.html "class in i4Framework.base.components")

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static class`
    
    `[ScrollBar.ScrollEvent](ScrollBar.ScrollEvent.html "class in i4Framework.base.components")`
    
*   Field Summary
    -------------
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component.html "class in i4Framework.base.components")
    
    `[endX](Component.html#endX), [endY](Component.html#endY), [height](Component.html#height), [startX](Component.html#startX), [startY](Component.html#startY), [width](Component.html#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ScrollBar](#%3Cinit%3E())()`
    
    `[ScrollBar](#%3Cinit%3E(i4Framework.base.Orientation))([Orientation](../Orientation.html "enum class in i4Framework.base") orientation)`
    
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
    
    `[paint](#paint(i4Framework.base.Context))([Context](../Context.html "interface in i4Framework.base") ctx)`
    
    `void`
    
    `[setMax](#setMax(int))(int newValue)`
    
    `void`
    
    `[setMin](#setMin(int))(int newValue)`
    
    `void`
    
    `[setScroll](#setScroll(int))(int newValue)`
    
    `void`
    
    `[setUnitIncrement](#setUnitIncrement(int))(int newValue)`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component.html "class in i4Framework.base.components")
    
    `[addDirectEventListener](Component.html#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component.html#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component.html#addLinkNumber()), [decLinkNumber](Component.html#decLinkNumber()), [fire](Component.html#fire(i4Framework.base.events.Event)), [fireLater](Component.html#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component.html#getLinkNumber()), [getLocker](Component.html#getLocker()), [invokeAll](Component.html#invokeAll()), [invokeAndWait](Component.html#invokeAndWait(java.lang.Runnable)), [invokeLater](Component.html#invokeLater(java.lang.Runnable)), [isVisible](Component.html#isVisible()), [onConstruct](Component.html#onConstruct()), [onDestruct](Component.html#onDestruct()), [removeDirectEventListener](Component.html#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component.html#removeEventListener(i4Framework.base.EventListener)), [repaint](Component.html#repaint()), [setEndX](Component.html#setEndX(i4Framework.base.points.Point)), [setEndY](Component.html#setEndY(i4Framework.base.points.Point)), [setHeight](Component.html#setHeight(float)), [setLocation](Component.html#setLocation(float,float)), [setSize](Component.html#setSize(float,float)), [setStartX](Component.html#setStartX(i4Framework.base.points.Point)), [setStartY](Component.html#setStartY(i4Framework.base.points.Point)), [setVisible](Component.html#setVisible(boolean)), [setWidth](Component.html#setWidth(float)), [setX](Component.html#setX(float)), [setY](Component.html#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### ScrollBar
        
        public ScrollBar()
        
    *   ### ScrollBar
        
        public ScrollBar([Orientation](../Orientation.html "enum class in i4Framework.base") orientation)
        
    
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
        
        public void paint([Context](../Context.html "interface in i4Framework.base") ctx)
        
        Overrides:
        
        `[paint](Component.html#paint(i4Framework.base.Context))` in class `[Component](Component.html "class in i4Framework.base.components")`