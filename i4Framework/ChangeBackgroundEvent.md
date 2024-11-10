Package [i4Framework.base.events.window](package-summary.html)

Class ChangeBackgroundEvent
===========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.events.Event](../Event.html "class in i4Framework.base.events")

[i4Framework.base.events.SingleEvent](../SingleEvent.html "class in i4Framework.base.events")

i4Framework.base.events.window.ChangeBackgroundEvent

* * *

public class ChangeBackgroundEvent extends [SingleEvent](../SingleEvent.html "class in i4Framework.base.events")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Component](../../components/Component.html "class in i4Framework.base.components")`
    
    `[component](#component)`
    
    `final [Color](../../Color.html "class in i4Framework.base")`
    
    `[newColor](#newColor)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ChangeBackgroundEvent](#%3Cinit%3E(i4Framework.base.components.Component,i4Framework.base.Color))([Component](../../components/Component.html "class in i4Framework.base.components") component, [Color](../../Color.html "class in i4Framework.base") newColor)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[SingleEvent](../SingleEvent.html "class in i4Framework.base.events")`
    
    `[combine](#combine(i4Framework.base.events.SingleEvent))([SingleEvent](../SingleEvent.html "class in i4Framework.base.events") old)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### component
        
        public final [Component](../../components/Component.html "class in i4Framework.base.components") component
        
    *   ### newColor
        
        public final [Color](../../Color.html "class in i4Framework.base") newColor
        
    
*   Constructor Details
    -------------------
    
    *   ### ChangeBackgroundEvent
        
        public ChangeBackgroundEvent([Component](../../components/Component.html "class in i4Framework.base.components") component, [Color](../../Color.html "class in i4Framework.base") newColor)
        
    
*   Method Details
    --------------
    
    *   ### combine
        
        public [SingleEvent](../SingleEvent.html "class in i4Framework.base.events") combine([SingleEvent](../SingleEvent.html "class in i4Framework.base.events") old)
        
        Specified by:
        
        `[combine](../SingleEvent.html#combine(i4Framework.base.events.SingleEvent))` in class `[SingleEvent](../SingleEvent.html "class in i4Framework.base.events")`