Package [i4Framework.base.events.components](package-summary.html)

Class RemoveComponentEvent
==========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.events.Event](../Event.html "class in i4Framework.base.events")

i4Framework.base.events.components.RemoveComponentEvent

* * *

public class RemoveComponentEvent extends [Event](../Event.html "class in i4Framework.base.events")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Component](../../components/Component.html "class in i4Framework.base.components")`
    
    `[child](#child)`
    
    `final [Container](../../components/Container.html "class in i4Framework.base.components")`
    
    `[parent](#parent)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[RemoveComponentEvent](#%3Cinit%3E(i4Framework.base.components.Container,i4Framework.base.components.Component))([Container](../../components/Container.html "class in i4Framework.base.components") parent, [Component](../../components/Component.html "class in i4Framework.base.components") child)`
    
*   Method Summary
    --------------
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### parent
        
        public final [Container](../../components/Container.html "class in i4Framework.base.components") parent
        
    *   ### child
        
        public final [Component](../../components/Component.html "class in i4Framework.base.components") child
        
    
*   Constructor Details
    -------------------
    
    *   ### RemoveComponentEvent
        
        public RemoveComponentEvent([Container](../../components/Container.html "class in i4Framework.base.components") parent, [Component](../../components/Component.html "class in i4Framework.base.components") child)