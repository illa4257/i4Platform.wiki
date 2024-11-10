Package [i4Framework.base.components](package-summary.html)

Class ScrollBar.ScrollEvent
===========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.events.Event](../events/Event.html "class in i4Framework.base.events")

i4Framework.base.components.ScrollBar.ScrollEvent

Enclosing class:

[ScrollBar](ScrollBar.html "class in i4Framework.base.components")

* * *

public static class ScrollBar.ScrollEvent extends [Event](../events/Event.html "class in i4Framework.base.events")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final int`
    
    `[delta](#delta)`
    
    `final int`
    
    `[newValue](#newValue)`
    
    `final int`
    
    `[oldValue](#oldValue)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ScrollEvent](#%3Cinit%3E(int,int))(int oldValue, int newValue)`
    
*   Method Summary
    --------------
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### oldValue
        
        public final int oldValue
        
    *   ### newValue
        
        public final int newValue
        
    *   ### delta
        
        public final int delta
        
    
*   Constructor Details
    -------------------
    
    *   ### ScrollEvent
        
        public ScrollEvent(int oldValue, int newValue)