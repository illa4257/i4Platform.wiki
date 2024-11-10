Package [i4Utils](package-summary)

Class FastList.EmptyState<E>
============================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Utils.FastList.State](FastList.State)<E>

i4Utils.FastList.EmptyState<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<E>`

Enclosing class:

[FastList](FastList)<[E](FastList)\>

* * *

public static class FastList.EmptyState<E> extends [FastList.State](FastList.State)<E>

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[EmptyState](#%3Cinit%3E(java.lang.Class))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<[E](FastList.EmptyState)> type)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[FastList.State](FastList.State)<[E](FastList.EmptyState)>`
    
    `[optimize](#optimize())()`
    
    ### Methods inherited from class i4Utils.[FastList.State](FastList.State)
    
    `[get](FastList.State#get(int)), [isEmpty](FastList.State#isEmpty()), [iterator](FastList.State#iterator()), [size](FastList.State#size()), [toArray](FastList.State#toArray())`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer)), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator())`
    

*   Constructor Details
    -------------------
    
    *   ### EmptyState
        
        public EmptyState([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<[E](FastList.EmptyState)\> type)
        
    
*   Method Details
    --------------
    
    *   ### optimize
        
        public [FastList.State](FastList.State)<[E](FastList.EmptyState)\> optimize()
        
        Overrides:
        
        `[optimize](FastList.State#optimize())` in class `[FastList.State](FastList.State)<[E](FastList.EmptyState)>`