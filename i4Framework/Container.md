Package [i4Framework.base.components](package-summary.html)

Class Container
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.components.Component](Component.html "class in i4Framework.base.components")

i4Framework.base.components.Container

All Implemented Interfaces:

`i4Utils.IDestructor`, `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[Component](Component.html "class in i4Framework.base.components")>`

Direct Known Subclasses:

`[Panel](Panel.html "class in i4Framework.base.components")`, `[ScrollPane](ScrollPane.html "class in i4Framework.base.components")`, `[Window](Window.html "class in i4Framework.base.components")`

* * *

public class Container extends [Component](Component.html "class in i4Framework.base.components") implements [Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[Component](Component.html "class in i4Framework.base.components")\>

*   Field Summary
    -------------
    
    ### Fields inherited from class i4Framework.base.components.[Component](Component.html "class in i4Framework.base.components")
    
    `[endX](Component.html#endX), [endY](Component.html#endY), [height](Component.html#height), [startX](Component.html#startX), [startY](Component.html#startY), [width](Component.html#width)`
    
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
    
    `[add](#add(i4Framework.base.components.Component))([Component](Component.html "class in i4Framework.base.components") component)`
    
    `void`
    
    `[clear](#clear())()`
    
    `boolean`
    
    `[contains](#contains(i4Framework.base.components.Component))([Component](Component.html "class in i4Framework.base.components") component)`
    
    `void`
    
    `[forEach](#forEach(java.util.function.Consumer))([Consumer](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Consumer.html "class or interface in java.util.function")<? super [Component](Component.html "class in i4Framework.base.components")> consumer)`
    
    `void`
    
    `[invokeAll](#invokeAll())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[Component](Component.html "class in i4Framework.base.components")>`
    
    `[iterator](#iterator())()`
    
    `final void`
    
    `[paintComponents](#paintComponents(i4Framework.base.Context))([Context](../Context.html "interface in i4Framework.base") ctx)`
    
    `boolean`
    
    `[remove](#remove(i4Framework.base.components.Component))([Component](Component.html "class in i4Framework.base.components") component)`
    
    `[Spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Spliterator.html "class or interface in java.util")<[Component](Component.html "class in i4Framework.base.components")>`
    
    `[spliterator](#spliterator())()`
    
    ### Methods inherited from class i4Framework.base.components.[Component](Component.html "class in i4Framework.base.components")
    
    `[addDirectEventListener](Component.html#addDirectEventListener(java.lang.Class,i4Framework.base.EventListener)), [addEventListener](Component.html#addEventListener(java.lang.Class,i4Framework.base.EventListener)), [addLinkNumber](Component.html#addLinkNumber()), [decLinkNumber](Component.html#decLinkNumber()), [fire](Component.html#fire(i4Framework.base.events.Event)), [fireLater](Component.html#fireLater(i4Framework.base.events.Event)), [getLinkNumber](Component.html#getLinkNumber()), [getLocker](Component.html#getLocker()), [invokeAndWait](Component.html#invokeAndWait(java.lang.Runnable)), [invokeLater](Component.html#invokeLater(java.lang.Runnable)), [isVisible](Component.html#isVisible()), [onConstruct](Component.html#onConstruct()), [onDestruct](Component.html#onDestruct()), [paint](Component.html#paint(i4Framework.base.Context)), [removeDirectEventListener](Component.html#removeDirectEventListener(i4Framework.base.EventListener)), [removeEventListener](Component.html#removeEventListener(i4Framework.base.EventListener)), [repaint](Component.html#repaint()), [setEndX](Component.html#setEndX(i4Framework.base.points.Point)), [setEndY](Component.html#setEndY(i4Framework.base.points.Point)), [setHeight](Component.html#setHeight(float)), [setLocation](Component.html#setLocation(float,float)), [setSize](Component.html#setSize(float,float)), [setStartX](Component.html#setStartX(i4Framework.base.points.Point)), [setStartY](Component.html#setStartY(i4Framework.base.points.Point)), [setVisible](Component.html#setVisible(boolean)), [setWidth](Component.html#setWidth(float)), [setX](Component.html#setX(float)), [setY](Component.html#setY(float))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### Container
        
        public Container()
        
    
*   Method Details
    --------------
    
    *   ### contains
        
        public boolean contains([Component](Component.html "class in i4Framework.base.components") component)
        
    *   ### clear
        
        public void clear()
        
    *   ### add
        
        public boolean add([Component](Component.html "class in i4Framework.base.components") component)
        
    *   ### remove
        
        public boolean remove([Component](Component.html "class in i4Framework.base.components") component)
        
    *   ### invokeAll
        
        public void invokeAll()
        
        Overrides:
        
        `[invokeAll](Component.html#invokeAll())` in class `[Component](Component.html "class in i4Framework.base.components")`
        
    *   ### paintComponents
        
        public final void paintComponents([Context](../Context.html "interface in i4Framework.base") ctx)
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[Component](Component.html "class in i4Framework.base.components")\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator() "class or interface in java.lang")` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[Component](Component.html "class in i4Framework.base.components")>`
        
    *   ### forEach
        
        public void forEach([Consumer](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Consumer.html "class or interface in java.util.function")<? super [Component](Component.html "class in i4Framework.base.components")\> consumer)
        
        Specified by:
        
        `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer) "class or interface in java.lang")` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[Component](Component.html "class in i4Framework.base.components")>`
        
    *   ### spliterator
        
        public [Spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Spliterator.html "class or interface in java.util")<[Component](Component.html "class in i4Framework.base.components")\> spliterator()
        
        Specified by:
        
        `[spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator() "class or interface in java.lang")` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[Component](Component.html "class in i4Framework.base.components")>`