Package [i4Framework.base.components](package-summary)

Class Component
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Framework.base.components.Component

All Implemented Interfaces:

`i4Utils.IDestructor`

Direct Known Subclasses:

`[Button](Button)`, `[Container](Container)`, `[Label](Label)`, `[ScrollBar](ScrollBar)`

* * *

public class Component extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) implements i4Utils.IDestructor

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [PointSet](PointSet)`
    
    `[endX](#endX)`
    
    `final [PointSet](PointSet)`
    
    `[endY](#endY)`
    
    `final [Point](Point)`
    
    `[height](#height)`
    
    `final [PointSet](PointSet)`
    
    `[startX](#startX)`
    
    `final [PointSet](PointSet)`
    
    `[startY](#startY)`
    
    `final [Point](Point)`
    
    `[width](#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Component](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `<T extends [Event](Event)>  
    [EventListener](EventListener)<T>`
    
    `[addDirectEventListener](#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<T> eventType, [EventListener](EventListener)<T> listener)`
    
    `<T extends [Event](Event)>  
    [EventListener](EventListener)<T>`
    
    `[addEventListener](#addEventListener(java.lang.Class,i4Framework.base.EventListener))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<T> eventType, [EventListener](EventListener)<T> listener)`
    
    `int`
    
    `[addLinkNumber](#addLinkNumber())()`
    
    `int`
    
    `[decLinkNumber](#decLinkNumber())()`
    
    `void`
    
    `[fire](#fire(i4Framework.base.events.Event))([Event](Event) event)`
    
    `void`
    
    `[fireLater](#fireLater(i4Framework.base.events.Event))([Event](Event) event)`
    
    `int`
    
    `[getLinkNumber](#getLinkNumber())()`
    
    `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`
    
    `[getLocker](#getLocker())()`
    
    `protected void`
    
    `[invokeAll](#invokeAll())()`
    
    `void`
    
    `[invokeAndWait](#invokeAndWait(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) runnable)`
    
    `void`
    
    `[invokeLater](#invokeLater(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) runnable)`
    
    `boolean`
    
    `[isVisible](#isVisible())()`
    
    `void`
    
    `[onConstruct](#onConstruct())()`
    
    `void`
    
    `[onDestruct](#onDestruct())()`
    
    `void`
    
    `[paint](#paint(i4Framework.base.Context))([Context](Context) context)`
    
    `<T extends [Event](Event)>  
    boolean`
    
    `[removeDirectEventListener](#removeDirectEventListener(i4Framework.base.EventListener))([EventListener](EventListener)<T> listener)`
    
    `<T extends [Event](Event)>  
    boolean`
    
    `[removeEventListener](#removeEventListener(i4Framework.base.EventListener))([EventListener](EventListener)<T> listener)`
    
    `void`
    
    `[repaint](#repaint())()`
    
    `void`
    
    `[setEndX](#setEndX(i4Framework.base.points.Point))([Point](Point) point)`
    
    `void`
    
    `[setEndY](#setEndY(i4Framework.base.points.Point))([Point](Point) point)`
    
    `void`
    
    `[setHeight](#setHeight(float))(float height)`
    
    `void`
    
    `[setLocation](#setLocation(float,float))(float x, float y)`
    
    `void`
    
    `[setSize](#setSize(float,float))(float width, float height)`
    
    `void`
    
    `[setStartX](#setStartX(i4Framework.base.points.Point))([Point](Point) point)`
    
    `void`
    
    `[setStartY](#setStartY(i4Framework.base.points.Point))([Point](Point) point)`
    
    `void`
    
    `[setVisible](#setVisible(boolean))(boolean visible)`
    
    `void`
    
    `[setWidth](#setWidth(float))(float width)`
    
    `void`
    
    `[setX](#setX(float))(float x)`
    
    `void`
    
    `[setY](#setY(float))(float y)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### startX
        
        public final [PointSet](PointSet) startX
        
    *   ### startY
        
        public final [PointSet](PointSet) startY
        
    *   ### endX
        
        public final [PointSet](PointSet) endX
        
    *   ### endY
        
        public final [PointSet](PointSet) endY
        
    *   ### width
        
        public final [Point](Point) width
        
    *   ### height
        
        public final [Point](Point) height
        
    
*   Constructor Details
    -------------------
    
    *   ### Component
        
        public Component()
        
    
*   Method Details
    --------------
    
    *   ### getLinkNumber
        
        public int getLinkNumber()
        
        Specified by:
        
        `getLinkNumber` in interface `i4Utils.IDestructor`
        
    *   ### addLinkNumber
        
        public int addLinkNumber()
        
        Specified by:
        
        `addLinkNumber` in interface `i4Utils.IDestructor`
        
    *   ### decLinkNumber
        
        public int decLinkNumber()
        
        Specified by:
        
        `decLinkNumber` in interface `i4Utils.IDestructor`
        
    *   ### onConstruct
        
        public void onConstruct()
        
        Specified by:
        
        `onConstruct` in interface `i4Utils.IDestructor`
        
    *   ### onDestruct
        
        public void onDestruct()
        
        Specified by:
        
        `onDestruct` in interface `i4Utils.IDestructor`
        
    *   ### getLocker
        
        public [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) getLocker()
        
    *   ### invokeAll
        
        protected void invokeAll()
        
    *   ### invokeLater
        
        public void invokeLater([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) runnable)
        
    *   ### invokeAndWait
        
        public void invokeAndWait([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) runnable) throws [InterruptedException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/InterruptedException.html)
        
        Throws:
        
        `[InterruptedException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/InterruptedException.html)`
        
    *   ### addEventListener
        
        public <T extends [Event](Event)\> [EventListener](EventListener)<T> addEventListener([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<T> eventType, [EventListener](EventListener)<T> listener)
        
    *   ### addDirectEventListener
        
        public <T extends [Event](Event)\> [EventListener](EventListener)<T> addDirectEventListener([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<T> eventType, [EventListener](EventListener)<T> listener)
        
    *   ### removeEventListener
        
        public <T extends [Event](Event)\> boolean removeEventListener([EventListener](EventListener)<T> listener)
        
    *   ### removeDirectEventListener
        
        public <T extends [Event](Event)\> boolean removeDirectEventListener([EventListener](EventListener)<T> listener)
        
    *   ### fire
        
        public void fire([Event](Event) event)
        
    *   ### fireLater
        
        public void fireLater([Event](Event) event)
        
    *   ### repaint
        
        public void repaint()
        
    *   ### setVisible
        
        public void setVisible(boolean visible)
        
    *   ### isVisible
        
        public boolean isVisible()
        
    *   ### setStartX
        
        public void setStartX([Point](Point) point)
        
    *   ### setStartY
        
        public void setStartY([Point](Point) point)
        
    *   ### setEndX
        
        public void setEndX([Point](Point) point)
        
    *   ### setEndY
        
        public void setEndY([Point](Point) point)
        
    *   ### setX
        
        public void setX(float x)
        
    *   ### setY
        
        public void setY(float y)
        
    *   ### setLocation
        
        public void setLocation(float x, float y)
        
    *   ### setWidth
        
        public void setWidth(float width)
        
    *   ### setHeight
        
        public void setHeight(float height)
        
    *   ### setSize
        
        public void setSize(float width, float height)
        
    *   ### paint
        
        public void paint([Context](Context) context)