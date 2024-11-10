Package [i4Framework.base.events](package-summary.html)

Class SingleEvent
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.events.Event](Event.html "class in i4Framework.base.events")

i4Framework.base.events.SingleEvent

Direct Known Subclasses:

`[CenterWindowEvent](window/CenterWindowEvent.html "class in i4Framework.base.events.window")`, `[ChangeBackgroundEvent](window/ChangeBackgroundEvent.html "class in i4Framework.base.events.window")`, `[ChangePointEvent](components/ChangePointEvent.html "class in i4Framework.base.events.components")`, `[ChangeTextEvent](components/ChangeTextEvent.html "class in i4Framework.base.events.components")`, `[RecalculateEvent](components/RecalculateEvent.html "class in i4Framework.base.events.components")`, `[RepaintEvent](components/RepaintEvent.html "class in i4Framework.base.events.components")`, `[VisibleEvent](VisibleEvent.html "class in i4Framework.base.events")`

* * *

public abstract class SingleEvent extends [Event](Event.html "class in i4Framework.base.events")

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[SingleEvent](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsAbstract Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `abstract [SingleEvent](SingleEvent.html "class in i4Framework.base.events")`
    
    `[combine](#combine(i4Framework.base.events.SingleEvent))([SingleEvent](SingleEvent.html "class in i4Framework.base.events") old)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Constructor Details
    -------------------
    
    *   ### SingleEvent
        
        public SingleEvent()
        
    
*   Method Details
    --------------
    
    *   ### combine
        
        public abstract [SingleEvent](SingleEvent.html "class in i4Framework.base.events") combine([SingleEvent](SingleEvent.html "class in i4Framework.base.events") old)