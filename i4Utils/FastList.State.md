Package [i4Utils](package-summary)

Class FastList.State<E>
=======================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.FastList.State<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<E>`

Direct Known Subclasses:

`[FastList.AddState](FastList.AddState)`, `[FastList.ArrayState](FastList.ArrayState)`, `[FastList.EmptyState](FastList.EmptyState)`, `[FastList.RemoveByIndexState](FastList.RemoveByIndexState)`

Enclosing class:

[FastList](FastList)<[E](FastList)\>

* * *

public static class FastList.State<E> extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) implements [Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<E>

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[State](#%3Cinit%3E(java.lang.Class))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<[E](FastList.State)> type)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[E](FastList.State)`
    
    `[get](#get(int))(int index)`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList.State)>`
    
    `[iterator](#iterator())()`
    
    `[FastList.State](FastList.State)<[E](FastList.State)>`
    
    `[optimize](#optimize())()`
    
    `int`
    
    `[size](#size())()`
    
    `[E](FastList.State)[]`
    
    `[toArray](#toArray())()`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer)), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator())`
    

*   Constructor Details
    -------------------
    
    *   ### State
        
        public State([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<[E](FastList.State)\> type)
        
    
*   Method Details
    --------------
    
    *   ### isEmpty
        
        public boolean isEmpty()
        
    *   ### size
        
        public int size()
        
    *   ### get
        
        public [E](FastList.State) get(int index)
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList.State)\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator())` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[E](FastList.State)>`
        
    *   ### optimize
        
        public [FastList.State](FastList.State)<[E](FastList.State)\> optimize()
        
    *   ### toArray
        
        public [E](FastList.State)\[\] toArray()