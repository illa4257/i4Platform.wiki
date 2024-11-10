Package [i4Framework.base.components](package-summary)

Class Label
===========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.components.Component](Component)

i4Framework.base.components.Label

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class Label extends [Component](Component)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[regExp](#regExp)`
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component)
    
    `[endX](Component#endX), [endY](Component#endY), [height](Component#height), [startX](Component#startX), [startY](Component#startY), [width](Component#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Label](#%3Cinit%3E())()`
    
    `[Label](#%3Cinit%3E(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) text)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[paint](#paint(i4Framework.base.Context))([Context](Context) ctx)`
    
    `void`
    
    `[setForeground](#setForeground(i4Framework.base.Color))([Color](Color) newColor)`
    
    `void`
    
    `[setHorizontalAlign](#setHorizontalAlign(i4Framework.base.HorizontalAlign))([HorizontalAlign](HorizontalAlign) align)`
    
    `void`
    
    `[setText](#setText(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) text)`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component#addLinkNumber()), [decLinkNumber](Component#decLinkNumber()), [fire](Component#fire(i4Framework.base.events.Event)), [fireLater](Component#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component#getLinkNumber()), [getLocker](Component#getLocker()), [invokeAll](Component#invokeAll()), [invokeAndWait](Component#invokeAndWait(java.lang.Runnable)), [invokeLater](Component#invokeLater(java.lang.Runnable)), [isVisible](Component#isVisible()), [onConstruct](Component#onConstruct()), [onDestruct](Component#onDestruct()), [removeDirectEventListener](Component#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component#removeEventListener(i4Framework.base.EventListener)), [repaint](Component#repaint()), [setEndX](Component#setEndX(i4Framework.base.points.Point)), [setEndY](Component#setEndY(i4Framework.base.points.Point)), [setHeight](Component#setHeight(float)), [setLocation](Component#setLocation(float,float)), [setSize](Component#setSize(float,float)), [setStartX](Component#setStartX(i4Framework.base.points.Point)), [setStartY](Component#setStartY(i4Framework.base.points.Point)), [setVisible](Component#setVisible(boolean)), [setWidth](Component#setWidth(float)), [setX](Component#setX(float)), [setY](Component#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### regExp
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) regExp
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Framework.base.components.Label.regExp)
        
    
*   Constructor Details
    -------------------
    
    *   ### Label
        
        public Label()
        
    *   ### Label
        
        public Label([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) text)
        
    
*   Method Details
    --------------
    
    *   ### paint
        
        public void paint([Context](Context) ctx)
        
        Overrides:
        
        `[paint](Component#paint(i4Framework.base.Context))` in class `[Component](Component)`
        
    *   ### setText
        
        public void setText([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) text)
        
    *   ### setHorizontalAlign
        
        public void setHorizontalAlign([HorizontalAlign](HorizontalAlign) align)
        
    *   ### setForeground
        
        public void setForeground([Color](Color) newColor)