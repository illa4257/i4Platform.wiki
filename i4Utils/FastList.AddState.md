Package [i4Utils](package-summary)

Class FastList.AddState<E>
==========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Utils.FastList.State](FastList.State)<E>

i4Utils.FastList.AddState<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<E>`

Enclosing class:

[FastList](FastList)<[E](FastList)\>

* * *

public static class FastList.AddState<E> extends [FastList.State](FastList.State)<E>

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [E](FastList.AddState)`
    
    `[element](#element)`
    
    `final int`
    
    `[index](#index)`
    
    `final [FastList.State](FastList.State)<[E](FastList.AddState)>`
    
    `[parent](#parent)`
    
    `final int`
    
    `[size](#size)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[AddState](#%3Cinit%3E(i4Utils.FastList.State,int,E))([FastList.State](FastList.State)<[E](FastList.AddState)> parent, int index, [E](FastList.AddState) element)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[E](FastList.AddState)`
    
    `[get](#get(int))(int index)`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList.AddState)>`
    
    `[iterator](#iterator())()`
    
    `int`
    
    `[size](#size())()`
    
    ### Methods inherited from class i4Utils.[FastList.State](FastList.State)
    
    `[optimize](FastList.State#optimize()), [toArray](FastList.State#toArray())`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer)), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator())`
    

*   Field Details
    -------------
    
    *   ### parent
        
        public final [FastList.State](FastList.State)<[E](FastList.AddState)\> parent
        
    *   ### index
        
        public final int index
        
    *   ### size
        
        public final int size
        
    *   ### element
        
        public final [E](FastList.AddState) element
        
    
*   Constructor Details
    -------------------
    
    *   ### AddState
        
        public AddState([FastList.State](FastList.State)<[E](FastList.AddState)\> parent, int index, [E](FastList.AddState) element)
        
    
*   Method Details
    --------------
    
    *   ### isEmpty
        
        public boolean isEmpty()
        
        Overrides:
        
        `[isEmpty](FastList.State#isEmpty())` in class `[FastList.State](FastList.State)<[E](FastList.AddState)>`
        
    *   ### size
        
        public int size()
        
        Overrides:
        
        `[size](FastList.State#size())` in class `[FastList.State](FastList.State)<[E](FastList.AddState)>`
        
    *   ### get
        
        public [E](FastList.AddState) get(int index)
        
        Overrides:
        
        `[get](FastList.State#get(int))` in class `[FastList.State](FastList.State)<[E](FastList.AddState)>`
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList.AddState)\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator())` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[E](FastList.AddState)>`
        
        Overrides:
        
        `[iterator](FastList.State#iterator())` in class `[FastList.State](FastList.State)<[E](FastList.AddState)>`