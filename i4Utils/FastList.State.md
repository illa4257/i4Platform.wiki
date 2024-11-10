Package [i4Utils](package-summary.html)

Class FastList.State<E>
=======================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Utils.FastList.State<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<E>`

Direct Known Subclasses:

`[FastList.AddState](FastList.AddState.html "class in i4Utils")`, `[FastList.ArrayState](FastList.ArrayState.html "class in i4Utils")`, `[FastList.EmptyState](FastList.EmptyState.html "class in i4Utils")`, `[FastList.RemoveByIndexState](FastList.RemoveByIndexState.html "class in i4Utils")`

Enclosing class:

[FastList](FastList.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")\>

* * *

public static class FastList.State<E> extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") implements [Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<E>

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[State](#%3Cinit%3E(java.lang.Class))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<[E](FastList.State.html "type parameter in FastList.State")> type)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[E](FastList.State.html "type parameter in FastList.State")`
    
    `[get](#get(int))(int index)`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[E](FastList.State.html "type parameter in FastList.State")>`
    
    `[iterator](#iterator())()`
    
    `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.State.html "type parameter in FastList.State")>`
    
    `[optimize](#optimize())()`
    
    `int`
    
    `[size](#size())()`
    
    `[E](FastList.State.html "type parameter in FastList.State")[]`
    
    `[toArray](#toArray())()`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer) "class or interface in java.lang"), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator() "class or interface in java.lang")`
    

*   Constructor Details
    -------------------
    
    *   ### State
        
        public State([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<[E](FastList.State.html "type parameter in FastList.State")\> type)
        
    
*   Method Details
    --------------
    
    *   ### isEmpty
        
        public boolean isEmpty()
        
    *   ### size
        
        public int size()
        
    *   ### get
        
        public [E](FastList.State.html "type parameter in FastList.State") get(int index)
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[E](FastList.State.html "type parameter in FastList.State")\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator() "class or interface in java.lang")` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[E](FastList.State.html "type parameter in FastList.State")>`
        
    *   ### optimize
        
        public [FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.State.html "type parameter in FastList.State")\> optimize()
        
    *   ### toArray
        
        public [E](FastList.State.html "type parameter in FastList.State")\[\] toArray()