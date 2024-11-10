Package [i4Utils](package-summary)

Class FastList.ArrayState<E>
============================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Utils.FastList.State](FastList.State)<E>

i4Utils.FastList.ArrayState<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<E>`

Enclosing class:

[FastList](FastList)<[E](FastList)\>

* * *

public static class FastList.ArrayState<E> extends [FastList.State](FastList.State)<E>

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [E](FastList.ArrayState)[]`
    
    `[elements](#elements)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ArrayState](#%3Cinit%3E(E%5B%5D))([E](FastList.ArrayState)[] array)`
    
    `[ArrayState](#%3Cinit%3E(i4Utils.FastList.State))([FastList.State](FastList.State)<[E](FastList.ArrayState)> state)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[E](FastList.ArrayState)`
    
    `[get](#get(int))(int index)`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList.ArrayState)>`
    
    `[iterator](#iterator())()`
    
    `[FastList.State](FastList.State)<[E](FastList.ArrayState)>`
    
    `[optimize](#optimize())()`
    
    `int`
    
    `[size](#size())()`
    
    ### Methods inherited from class i4Utils.[FastList.State](FastList.State)
    
    `[toArray](FastList.State#toArray())`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer)), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator())`
    

*   Field Details
    -------------
    
    *   ### elements
        
        public final [E](FastList.ArrayState)\[\] elements
        
    
*   Constructor Details
    -------------------
    
    *   ### ArrayState
        
        public ArrayState([E](FastList.ArrayState)\[\] array)
        
    *   ### ArrayState
        
        public ArrayState([FastList.State](FastList.State)<[E](FastList.ArrayState)\> state)
        
    
*   Method Details
    --------------
    
    *   ### isEmpty
        
        public boolean isEmpty()
        
        Overrides:
        
        `[isEmpty](FastList.State#isEmpty())` in class `[FastList.State](FastList.State)<[E](FastList.ArrayState)>`
        
    *   ### size
        
        public int size()
        
        Overrides:
        
        `[size](FastList.State#size())` in class `[FastList.State](FastList.State)<[E](FastList.ArrayState)>`
        
    *   ### get
        
        public [E](FastList.ArrayState) get(int index)
        
        Overrides:
        
        `[get](FastList.State#get(int))` in class `[FastList.State](FastList.State)<[E](FastList.ArrayState)>`
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList.ArrayState)\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator())` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[E](FastList.ArrayState)>`
        
        Overrides:
        
        `[iterator](FastList.State#iterator())` in class `[FastList.State](FastList.State)<[E](FastList.ArrayState)>`
        
    *   ### optimize
        
        public [FastList.State](FastList.State)<[E](FastList.ArrayState)\> optimize()
        
        Overrides:
        
        `[optimize](FastList.State#optimize())` in class `[FastList.State](FastList.State)<[E](FastList.ArrayState)>`