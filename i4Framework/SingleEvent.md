Package [i4Framework.base.events](package-summary)

Class SingleEvent
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.events.Event](Event)

i4Framework.base.events.SingleEvent

Direct Known Subclasses:

`[CenterWindowEvent](CenterWindowEvent)`, `[ChangeBackgroundEvent](ChangeBackgroundEvent)`, `[ChangePointEvent](ChangePointEvent)`, `[ChangeTextEvent](ChangeTextEvent)`, `[RecalculateEvent](RecalculateEvent)`, `[RepaintEvent](RepaintEvent)`, `[VisibleEvent](VisibleEvent)`

* * *

public abstract class SingleEvent extends [Event](Event)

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
    
    `abstract [SingleEvent](SingleEvent)`
    
    `[combine](#combine(i4Framework.base.events.SingleEvent))([SingleEvent](SingleEvent) old)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Constructor Details
    -------------------
    
    *   ### SingleEvent
        
        public SingleEvent()
        
    
*   Method Details
    --------------
    
    *   ### combine
        
        public abstract [SingleEvent](SingleEvent) combine([SingleEvent](SingleEvent) old)