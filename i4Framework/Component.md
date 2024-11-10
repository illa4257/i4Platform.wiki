Package [i4Framework.base.components](package-summary.html)

Class Component
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Framework.base.components.Component

All Implemented Interfaces:

`i4Utils.IDestructor`

Direct Known Subclasses:

`[Button](Button.html "class in i4Framework.base.components")`, `[Container](Container.html "class in i4Framework.base.components")`, `[Label](Label.html "class in i4Framework.base.components")`, `[ScrollBar](ScrollBar.html "class in i4Framework.base.components")`

* * *

public class Component extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") implements i4Utils.IDestructor

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [PointSet](../points/PointSet.html "class in i4Framework.base.points")`
    
    `[endX](#endX)`
    
    `final [PointSet](../points/PointSet.html "class in i4Framework.base.points")`
    
    `[endY](#endY)`
    
    `final [Point](../points/Point.html "class in i4Framework.base.points")`
    
    `[height](#height)`
    
    `final [PointSet](../points/PointSet.html "class in i4Framework.base.points")`
    
    `[startX](#startX)`
    
    `final [PointSet](../points/PointSet.html "class in i4Framework.base.points")`
    
    `[startY](#startY)`
    
    `final [Point](../points/Point.html "class in i4Framework.base.points")`
    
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
    
    `<T extends [Event](../events/Event.html "class in i4Framework.base.events")>  
    [EventListener](../EventListener.html "interface in i4Framework.base")<T>`
    
    `[addDirectEventListener](#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<T> eventType, [EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)`
    
    `<T extends [Event](../events/Event.html "class in i4Framework.base.events")>  
    [EventListener](../EventListener.html "interface in i4Framework.base")<T>`
    
    `[addEventListener](#addEventListener(java.lang.Class,i4Framework.base.EventListener))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<T> eventType, [EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)`
    
    `int`
    
    `[addLinkNumber](#addLinkNumber())()`
    
    `int`
    
    `[decLinkNumber](#decLinkNumber())()`
    
    `void`
    
    `[fire](#fire(i4Framework.base.events.Event))([Event](../events/Event.html "class in i4Framework.base.events") event)`
    
    `void`
    
    `[fireLater](#fireLater(i4Framework.base.events.Event))([Event](../events/Event.html "class in i4Framework.base.events") event)`
    
    `int`
    
    `[getLinkNumber](#getLinkNumber())()`
    
    `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")`
    
    `[getLocker](#getLocker())()`
    
    `protected void`
    
    `[invokeAll](#invokeAll())()`
    
    `void`
    
    `[invokeAndWait](#invokeAndWait(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") runnable)`
    
    `void`
    
    `[invokeLater](#invokeLater(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") runnable)`
    
    `boolean`
    
    `[isVisible](#isVisible())()`
    
    `void`
    
    `[onConstruct](#onConstruct())()`
    
    `void`
    
    `[onDestruct](#onDestruct())()`
    
    `void`
    
    `[paint](#paint(i4Framework.base.Context))([Context](../Context.html "interface in i4Framework.base") context)`
    
    `<T extends [Event](../events/Event.html "class in i4Framework.base.events")>  
    boolean`
    
    `[removeDirectEventListener](#removeDirectEventListener(i4Framework.base.EventListener))([EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)`
    
    `<T extends [Event](../events/Event.html "class in i4Framework.base.events")>  
    boolean`
    
    `[removeEventListener](#removeEventListener(i4Framework.base.EventListener))([EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)`
    
    `void`
    
    `[repaint](#repaint())()`
    
    `void`
    
    `[setEndX](#setEndX(i4Framework.base.points.Point))([Point](../points/Point.html "class in i4Framework.base.points") point)`
    
    `void`
    
    `[setEndY](#setEndY(i4Framework.base.points.Point))([Point](../points/Point.html "class in i4Framework.base.points") point)`
    
    `void`
    
    `[setHeight](#setHeight(float))(float height)`
    
    `void`
    
    `[setLocation](#setLocation(float,float))(float x, float y)`
    
    `void`
    
    `[setSize](#setSize(float,float))(float width, float height)`
    
    `void`
    
    `[setStartX](#setStartX(i4Framework.base.points.Point))([Point](../points/Point.html "class in i4Framework.base.points") point)`
    
    `void`
    
    `[setStartY](#setStartY(i4Framework.base.points.Point))([Point](../points/Point.html "class in i4Framework.base.points") point)`
    
    `void`
    
    `[setVisible](#setVisible(boolean))(boolean visible)`
    
    `void`
    
    `[setWidth](#setWidth(float))(float width)`
    
    `void`
    
    `[setX](#setX(float))(float x)`
    
    `void`
    
    `[setY](#setY(float))(float y)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### startX
        
        public final [PointSet](../points/PointSet.html "class in i4Framework.base.points") startX
        
    *   ### startY
        
        public final [PointSet](../points/PointSet.html "class in i4Framework.base.points") startY
        
    *   ### endX
        
        public final [PointSet](../points/PointSet.html "class in i4Framework.base.points") endX
        
    *   ### endY
        
        public final [PointSet](../points/PointSet.html "class in i4Framework.base.points") endY
        
    *   ### width
        
        public final [Point](../points/Point.html "class in i4Framework.base.points") width
        
    *   ### height
        
        public final [Point](../points/Point.html "class in i4Framework.base.points") height
        
    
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
        
        public [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") getLocker()
        
    *   ### invokeAll
        
        protected void invokeAll()
        
    *   ### invokeLater
        
        public void invokeLater([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") runnable)
        
    *   ### invokeAndWait
        
        public void invokeAndWait([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") runnable) throws [InterruptedException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/InterruptedException.html "class or interface in java.lang")
        
        Throws:
        
        `[InterruptedException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/InterruptedException.html "class or interface in java.lang")`
        
    *   ### addEventListener
        
        public <T extends [Event](../events/Event.html "class in i4Framework.base.events")\> [EventListener](../EventListener.html "interface in i4Framework.base")<T> addEventListener([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<T> eventType, [EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)
        
    *   ### addDirectEventListener
        
        public <T extends [Event](../events/Event.html "class in i4Framework.base.events")\> [EventListener](../EventListener.html "interface in i4Framework.base")<T> addDirectEventListener([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<T> eventType, [EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)
        
    *   ### removeEventListener
        
        public <T extends [Event](../events/Event.html "class in i4Framework.base.events")\> boolean removeEventListener([EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)
        
    *   ### removeDirectEventListener
        
        public <T extends [Event](../events/Event.html "class in i4Framework.base.events")\> boolean removeDirectEventListener([EventListener](../EventListener.html "interface in i4Framework.base")<T> listener)
        
    *   ### fire
        
        public void fire([Event](../events/Event.html "class in i4Framework.base.events") event)
        
    *   ### fireLater
        
        public void fireLater([Event](../events/Event.html "class in i4Framework.base.events") event)
        
    *   ### repaint
        
        public void repaint()
        
    *   ### setVisible
        
        public void setVisible(boolean visible)
        
    *   ### isVisible
        
        public boolean isVisible()
        
    *   ### setStartX
        
        public void setStartX([Point](../points/Point.html "class in i4Framework.base.points") point)
        
    *   ### setStartY
        
        public void setStartY([Point](../points/Point.html "class in i4Framework.base.points") point)
        
    *   ### setEndX
        
        public void setEndX([Point](../points/Point.html "class in i4Framework.base.points") point)
        
    *   ### setEndY
        
        public void setEndY([Point](../points/Point.html "class in i4Framework.base.points") point)
        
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
        
        public void paint([Context](../Context.html "interface in i4Framework.base") context)