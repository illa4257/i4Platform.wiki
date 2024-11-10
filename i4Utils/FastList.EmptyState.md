Package [i4Utils](package-summary.html)

Class FastList.EmptyState<E>
============================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Utils.FastList.State](FastList.State.html "class in i4Utils")<E>

i4Utils.FastList.EmptyState<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<E>`

Enclosing class:

[FastList](FastList.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")\>

* * *

public static class FastList.EmptyState<E> extends [FastList.State](FastList.State.html "class in i4Utils")<E>

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[EmptyState](#%3Cinit%3E(java.lang.Class))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<[E](FastList.EmptyState.html "type parameter in FastList.EmptyState")> type)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.EmptyState.html "type parameter in FastList.EmptyState")>`
    
    `[optimize](#optimize())()`
    
    ### Methods inherited from class i4Utils.[FastList.State](FastList.State.html "class in i4Utils")
    
    `[get](FastList.State.html#get(int)), [isEmpty](FastList.State.html#isEmpty()), [iterator](FastList.State.html#iterator()), [size](FastList.State.html#size()), [toArray](FastList.State.html#toArray())`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer) "class or interface in java.lang"), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator() "class or interface in java.lang")`
    

*   Constructor Details
    -------------------
    
    *   ### EmptyState
        
        public EmptyState([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<[E](FastList.EmptyState.html "type parameter in FastList.EmptyState")\> type)
        
    
*   Method Details
    --------------
    
    *   ### optimize
        
        public [FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.EmptyState.html "type parameter in FastList.EmptyState")\> optimize()
        
        Overrides:
        
        `[optimize](FastList.State.html#optimize())` in class `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.EmptyState.html "type parameter in FastList.EmptyState")>`