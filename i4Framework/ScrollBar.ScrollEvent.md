Package [i4Framework.base.components](package-summary)

Class ScrollBar.ScrollEvent
===========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.events.Event](Event)

i4Framework.base.components.ScrollBar.ScrollEvent

Enclosing class:

[ScrollBar](ScrollBar)

* * *

public static class ScrollBar.ScrollEvent extends [Event](Event)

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
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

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