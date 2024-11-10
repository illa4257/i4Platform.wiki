Package [i4Framework.base.events.window](package-summary)

Class ChangeBackgroundEvent
===========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.events.Event](Event)

[i4Framework.base.events.SingleEvent](SingleEvent)

i4Framework.base.events.window.ChangeBackgroundEvent

* * *

public class ChangeBackgroundEvent extends [SingleEvent](SingleEvent)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Component](Component)`
    
    `[component](#component)`
    
    `final [Color](Color)`
    
    `[newColor](#newColor)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ChangeBackgroundEvent](#%3Cinit%3E(i4Framework.base.components.Component,i4Framework.base.Color))([Component](Component) component, [Color](Color) newColor)`
    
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
    
    *   ### component
        
        public final [Component](Component) component
        
    *   ### newColor
        
        public final [Color](Color) newColor
        
    
*   Constructor Details
    -------------------
    
    *   ### ChangeBackgroundEvent
        
        public ChangeBackgroundEvent([Component](Component) component, [Color](Color) newColor)
        
    
*   Method Details
    --------------
    
    *   ### combine
        
        public [SingleEvent](SingleEvent) combine([SingleEvent](SingleEvent) old)
        
        Specified by:
        
        `[combine](SingleEvent#combine(i4Framework.base.events.SingleEvent))` in class `[SingleEvent](SingleEvent)`