Package [i4Utils](package-summary.html)

Class FastList.AddState<E>
==========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Utils.FastList.State](FastList.State.html "class in i4Utils")<E>

i4Utils.FastList.AddState<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<E>`

Enclosing class:

[FastList](FastList.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")\>

* * *

public static class FastList.AddState<E> extends [FastList.State](FastList.State.html "class in i4Utils")<E>

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [E](FastList.AddState.html "type parameter in FastList.AddState")`
    
    `[element](#element)`
    
    `final int`
    
    `[index](#index)`
    
    `final [FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
    
    `[parent](#parent)`
    
    `final int`
    
    `[size](#size)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[AddState](#%3Cinit%3E(i4Utils.FastList.State,int,E))([FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")> parent, int index, [E](FastList.AddState.html "type parameter in FastList.AddState") element)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[E](FastList.AddState.html "type parameter in FastList.AddState")`
    
    `[get](#get(int))(int index)`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
    
    `[iterator](#iterator())()`
    
    `int`
    
    `[size](#size())()`
    
    ### Methods inherited from class i4Utils.[FastList.State](FastList.State.html "class in i4Utils")
    
    `[optimize](FastList.State.html#optimize()), [toArray](FastList.State.html#toArray())`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer) "class or interface in java.lang"), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#spliterator() "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### parent
        
        public final [FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")\> parent
        
    *   ### index
        
        public final int index
        
    *   ### size
        
        public final int size
        
    *   ### element
        
        public final [E](FastList.AddState.html "type parameter in FastList.AddState") element
        
    
*   Constructor Details
    -------------------
    
    *   ### AddState
        
        public AddState([FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")\> parent, int index, [E](FastList.AddState.html "type parameter in FastList.AddState") element)
        
    
*   Method Details
    --------------
    
    *   ### isEmpty
        
        public boolean isEmpty()
        
        Overrides:
        
        `[isEmpty](FastList.State.html#isEmpty())` in class `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
        
    *   ### size
        
        public int size()
        
        Overrides:
        
        `[size](FastList.State.html#size())` in class `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
        
    *   ### get
        
        public [E](FastList.AddState.html "type parameter in FastList.AddState") get(int index)
        
        Overrides:
        
        `[get](FastList.State.html#get(int))` in class `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[E](FastList.AddState.html "type parameter in FastList.AddState")\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator() "class or interface in java.lang")` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
        
        Overrides:
        
        `[iterator](FastList.State.html#iterator())` in class `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`