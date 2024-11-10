Package [i4Framework.base.components](package-summary)

Class Container
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.components.Component](Component)

i4Framework.base.components.Container

All Implemented Interfaces:

`i4Utils.IDestructor`, `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`

Direct Known Subclasses:

`[Panel](Panel)`, `[ScrollPane](ScrollPane)`, `[Window](Window)`

* * *

public class Container extends [Component](Component) implements [Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)\>

*   Field Summary
    -------------
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component)
    
    `[endX](Component#endX), [endY](Component#endY), [height](Component#height), [startX](Component#startX), [startY](Component#startY), [width](Component#width)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Container](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `boolean`
    
    `[add](#add(i4Framework.base.components.Component))([Component](Component) component)`
    
    `void`
    
    `[clear](#clear())()`
    
    `boolean`
    
    `[contains](#contains(i4Framework.base.components.Component))([Component](Component) component)`
    
    `void`
    
    `[forEach](#forEach(java.util.function.Consumer))([Consumer](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Consumer.html)<? super [Component](Component)> consumer)`
    
    `void`
    
    `[invokeAll](#invokeAll())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[Component](Component)>`
    
    `[iterator](#iterator())()`
    
    `final void`
    
    `[paintComponents](#paintComponents(i4Framework.base.Context))([Context](Context) ctx)`
    
    `boolean`
    
    `[remove](#remove(i4Framework.base.components.Component))([Component](Component) component)`
    
    `[Spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Spliterator.html)<[Component](Component)>`
    
    `[spliterator](#spliterator())()`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component)
    
    `[addDirectEventListener](Component#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component#addLinkNumber()), [decLinkNumber](Component#decLinkNumber()), [fire](Component#fire(i4Framework.base.events.Event)), [fireLater](Component#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component#getLinkNumber()), [getLocker](Component#getLocker()), [invokeAndWait](Component#invokeAndWait(java.lang.Runnable)), [invokeLater](Component#invokeLater(java.lang.Runnable)), [isVisible](Component#isVisible()), [onConstruct](Component#onConstruct()), [onDestruct](Component#onDestruct()), [paint](Component#paint(i4Framework.base.Context)), [removeDirectEventListener](Component#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component#removeEventListener(i4Framework.base.EventListener)), [repaint](Component#repaint()), [setEndX](Component#setEndX(i4Framework.base.points.Point)), [setEndY](Component#setEndY(i4Framework.base.points.Point)), [setHeight](Component#setHeight(float)), [setLocation](Component#setLocation(float,float)), [setSize](Component#setSize(float,float)), [setStartX](Component#setStartX(i4Framework.base.points.Point)), [setStartY](Component#setStartY(i4Framework.base.points.Point)), [setVisible](Component#setVisible(boolean)), [setWidth](Component#setWidth(float)), [setX](Component#setX(float)), [setY](Component#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### Container
        
        public Container()
        
    
*   Method Details
    --------------
    
    *   ### contains
        
        public boolean contains([Component](Component) component)
        
    *   ### clear
        
        public void clear()
        
    *   ### add
        
        public boolean add([Component](Component) component)
        
    *   ### remove
        
        public boolean remove([Component](Component) component)
        
    *   ### invokeAll
        
        public void invokeAll()
        
        Overrides:
        
        `[invokeAll](Component#invokeAll())` in class `[Component](Component)`
        
    *   ### paintComponents
        
        public final void paintComponents([Context](Context) ctx)
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[Component](Component)\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator())` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`
        
    *   ### forEach
        
        public void forEach([Consumer](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Consumer.html)<? super [Component](Component)\> consumer)
        
        Specified by:
        
        `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer))` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`
        
    *   ### spliterator
        
        public [Spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Spliterator.html)<[Component](Component)\> spliterator()
        
        Specified by:
        
        `[spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator())` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[Component](Component)>`