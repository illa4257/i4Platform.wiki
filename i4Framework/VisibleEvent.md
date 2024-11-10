Package [i4Framework.base.events](package-summary)

Class VisibleEvent
==================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.events.Event](Event)

[i4Framework.base.events.SingleEvent](SingleEvent)

i4Framework.base.events.VisibleEvent

* * *

public class VisibleEvent extends [SingleEvent](SingleEvent)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final boolean`
    
    `[value](#value)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[VisibleEvent](#%3Cinit%3E(boolean))(boolean newValue)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[SingleEvent](SingleEvent)`
    
    `[combine](#combine(i4Framework.base.events.SingleEvent))([SingleEvent](SingleEvent) old)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### value
        
        public final boolean value
        
    
*   Constructor Details
    -------------------
    
    *   ### VisibleEvent
        
        public VisibleEvent(boolean newValue)
        
    
*   Method Details
    --------------
    
    *   ### combine
        
        public [SingleEvent](SingleEvent) combine([SingleEvent](SingleEvent) old)
        
        Specified by:
        
        `[combine](SingleEvent#combine(i4Framework.base.events.SingleEvent))` in class `[SingleEvent](SingleEvent)`