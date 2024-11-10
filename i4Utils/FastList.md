Package [i4Utils](package-summary)

Class FastList<E>
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[java.util.AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)<E>

[java.util.AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<E>

i4Utils.FastList<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<E>`, `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<E>`, `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<E>`

* * *

public class FastList<E> extends [AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<E>

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static class`
    
    `[FastList.AddState](FastList.AddState)<[E](FastList.AddState)>`
    
    `static class`
    
    `[FastList.ArrayState](FastList.ArrayState)<[E](FastList.ArrayState)>`
    
    `static class`
    
    `[FastList.EmptyState](FastList.EmptyState)<[E](FastList.EmptyState)>`
    
    `static class`
    
    `[FastList.RemoveByIndexState](FastList.RemoveByIndexState)<[E](FastList.RemoveByIndexState)>`
    
    `static class`
    
    `[FastList.State](FastList.State)<[E](FastList.State)>`
    
*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`
    
    `[writeLocker](#writeLocker)`
    
    ### Fields inherited from class java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)
    
    `[modCount](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#modCount)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[FastList](#%3Cinit%3E(E%5B%5D))([E](FastList)[] array)`
    
    `[FastList](#%3Cinit%3E(java.lang.Class))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<[E](FastList)> type)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[add](#add(int,E))(int index, [E](FastList) element)`
    
    `void`
    
    `[clear](#clear())()`
    
    `[E](FastList)`
    
    `[get](#get(int))(int index)`
    
    `[FastList.State](FastList.State)<[E](FastList)>`
    
    `[getState](#getState())()`
    
    `[FastList.State](FastList.State)<[E](FastList)>`
    
    `[getStateAndClear](#getStateAndClear())()`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList)>`
    
    `[iterator](#iterator())()`
    
    `void`
    
    `[optimize](#optimize())()`
    
    `void`
    
    `[setState](#setState(i4Utils.FastList.State))([FastList.State](FastList.State)<[E](FastList)> newState)`
    
    `int`
    
    `[size](#size())()`
    
    `[E](FastList)[]`
    
    `[toArray](#toArray())()`
    
    ### Methods inherited from class java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)
    
    `[add](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#add(E)), [addAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#addAll(int,java.util.Collection)), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#equals(java.lang.Object)), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#hashCode()), [indexOf](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#indexOf(java.lang.Object)), [lastIndexOf](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#lastIndexOf(java.lang.Object)), [listIterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#listIterator()), [listIterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#listIterator(int)), [remove](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#remove(int)), [removeRange](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#removeRange(int,int)), [set](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#set(int,E)), [subList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#subList(int,int))`
    
    ### Methods inherited from class java.util.[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)
    
    `[addAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#addAll(java.util.Collection)), [contains](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#contains(java.lang.Object)), [containsAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#containsAll(java.util.Collection)), [remove](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#remove(java.lang.Object)), [removeAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#removeAll(java.util.Collection)), [retainAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#retainAll(java.util.Collection)), [toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#toArray(T%5B%5D)), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#toString())`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface java.util.[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)
    
    `[parallelStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#parallelStream()), [removeIf](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate)), [stream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#stream()), [toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#toArray(java.util.function.IntFunction))`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer))`
    
    ### Methods inherited from interface java.util.[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)
    
    `[addAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#addAll(java.util.Collection)), [contains](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#contains(java.lang.Object)), [containsAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#containsAll(java.util.Collection)), [remove](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#remove(java.lang.Object)), [removeAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#removeAll(java.util.Collection)), [replaceAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#replaceAll(java.util.function.UnaryOperator)), [retainAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#retainAll(java.util.Collection)), [sort](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#sort(java.util.Comparator)), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#spliterator()), [toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#toArray(T%5B%5D))`
    

*   Field Details
    -------------
    
    *   ### writeLocker
        
        public final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) writeLocker
        
    
*   Constructor Details
    -------------------
    
    *   ### FastList
        
        public FastList([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html)<[E](FastList)\> type)
        
    *   ### FastList
        
        public FastList([E](FastList)\[\] array)
        
    
*   Method Details
    --------------
    
    *   ### getState
        
        public [FastList.State](FastList.State)<[E](FastList)\> getState()
        
    *   ### setState
        
        public void setState([FastList.State](FastList.State)<[E](FastList)\> newState)
        
    *   ### optimize
        
        public void optimize()
        
    *   ### isEmpty
        
        public boolean isEmpty()
        
        Specified by:
        
        `[isEmpty](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#isEmpty())` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<[E](FastList)>`
        
        Specified by:
        
        `[isEmpty](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#isEmpty())` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Overrides:
        
        `[isEmpty](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#isEmpty())` in class `[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)<[E](FastList)>`
        
    *   ### size
        
        public int size()
        
        Specified by:
        
        `[size](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#size())` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<[E](FastList)>`
        
        Specified by:
        
        `[size](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#size())` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Specified by:
        
        `[size](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#size())` in class `[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)<[E](FastList)>`
        
    *   ### get
        
        public [E](FastList) get(int index)
        
        Specified by:
        
        `[get](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#get(int))` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Specified by:
        
        `[get](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#get(int))` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<[E](FastList)>`
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html)<[E](FastList)\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#iterator())` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<[E](FastList)>`
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator())` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<[E](FastList)>`
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#iterator())` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Overrides:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#iterator())` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<[E](FastList)>`
        
    *   ### add
        
        public void add(int index, [E](FastList) element)
        
        Specified by:
        
        `[add](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#add(int,E))` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Overrides:
        
        `[add](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#add(int,E))` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<[E](FastList)>`
        
    *   ### clear
        
        public void clear()
        
        Specified by:
        
        `[clear](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#clear())` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<[E](FastList)>`
        
        Specified by:
        
        `[clear](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#clear())` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Overrides:
        
        `[clear](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#clear())` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<[E](FastList)>`
        
    *   ### getStateAndClear
        
        public [FastList.State](FastList.State)<[E](FastList)\> getStateAndClear()
        
    *   ### toArray
        
        public [E](FastList)\[\] toArray()
        
        Specified by:
        
        `[toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#toArray())` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<[E](FastList)>`
        
        Specified by:
        
        `[toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#toArray())` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<[E](FastList)>`
        
        Overrides:
        
        `[toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#toArray())` in class `[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)<[E](FastList)>`