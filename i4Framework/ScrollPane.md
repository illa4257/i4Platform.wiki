Package [i4Framework.base.components](package-summary)

Class ScrollPane
================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.components.Component](Component)

[i4Framework.base.components.Container](Container)

i4Framework.base.components.ScrollPane

All Implemented Interfaces:

`i4Utils.IDestructor`, `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`

* * *

public class ScrollPane extends [Container](Container)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [ScrollBar](ScrollBar)`
    
    `[hBar](#hBar)`
    
    `final [ScrollBar](ScrollBar)`
    
    `[vBar](#vBar)`
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component)
    
    `[endX](Component#endX), [endY](Component#endY), [height](Component#height), [startX](Component#startX), [startY](Component#startY), [width](Component#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ScrollPane](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[paint](#paint(i4Framework.base.Context))([Context](Context) ctx)`
    
    `void`
    
    `[setContent](#setContent(i4Framework.base.components.Container))([Container](Container) container)`
    
    `void`
    
    `[setScroll](#setScroll(int,int))(int x, int y)`
    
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
    
    *   ### vBar
        
        public final [ScrollBar](ScrollBar) vBar
        
    *   ### hBar
        
        public final [ScrollBar](ScrollBar) hBar
        
    
*   Constructor Details
    -------------------
    
    *   ### ScrollPane
        
        public ScrollPane()
        
    
*   Method Details
    --------------
    
    *   ### setContent
        
        public void setContent([Container](Container) container)
        
    *   ### setScroll
        
        public void setScroll(int x, int y)
        
    *   ### paint
        
        public void paint([Context](Context) ctx)
        
        Overrides:
        
        `[paint](Component#paint)` in class `[Component](Component)`