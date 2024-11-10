Package [i4Utils](package-summary.html)

Class FastList<E>
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[java.util.AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")<E>

[java.util.AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<E>

i4Utils.FastList<E>

All Implemented Interfaces:

`[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<E>`, `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<E>`, `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<E>`

* * *

public class FastList<E> extends [AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<E>

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static class`
    
    `[FastList.AddState](FastList.AddState.html "class in i4Utils")<[E](FastList.AddState.html "type parameter in FastList.AddState")>`
    
    `static class`
    
    `[FastList.ArrayState](FastList.ArrayState.html "class in i4Utils")<[E](FastList.ArrayState.html "type parameter in FastList.ArrayState")>`
    
    `static class`
    
    `[FastList.EmptyState](FastList.EmptyState.html "class in i4Utils")<[E](FastList.EmptyState.html "type parameter in FastList.EmptyState")>`
    
    `static class`
    
    `[FastList.RemoveByIndexState](FastList.RemoveByIndexState.html "class in i4Utils")<[E](FastList.RemoveByIndexState.html "type parameter in FastList.RemoveByIndexState")>`
    
    `static class`
    
    `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.State.html "type parameter in FastList.State")>`
    
*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")`
    
    `[writeLocker](#writeLocker)`
    
    ### Fields inherited from class java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")
    
    `[modCount](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#modCount "class or interface in java.util")`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[FastList](#%3Cinit%3E(E%5B%5D))([E](FastList.html "type parameter in FastList")[] array)`
    
    `[FastList](#%3Cinit%3E(java.lang.Class))([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<[E](FastList.html "type parameter in FastList")> type)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[add](#add(int,E))(int index, [E](FastList.html "type parameter in FastList") element)`
    
    `void`
    
    `[clear](#clear())()`
    
    `[E](FastList.html "type parameter in FastList")`
    
    `[get](#get(int))(int index)`
    
    `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")>`
    
    `[getState](#getState())()`
    
    `[FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")>`
    
    `[getStateAndClear](#getStateAndClear())()`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `[Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
    
    `[iterator](#iterator())()`
    
    `void`
    
    `[optimize](#optimize())()`
    
    `void`
    
    `[setState](#setState(i4Utils.FastList.State))([FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")> newState)`
    
    `int`
    
    `[size](#size())()`
    
    `[E](FastList.html "type parameter in FastList")[]`
    
    `[toArray](#toArray())()`
    
    ### Methods inherited from class java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")
    
    `[add](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#add(E) "class or interface in java.util"), [addAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#addAll(int,java.util.Collection) "class or interface in java.util"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#equals(java.lang.Object) "class or interface in java.util"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#hashCode() "class or interface in java.util"), [indexOf](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#indexOf(java.lang.Object) "class or interface in java.util"), [lastIndexOf](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#lastIndexOf(java.lang.Object) "class or interface in java.util"), [listIterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#listIterator() "class or interface in java.util"), [listIterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#listIterator(int) "class or interface in java.util"), [remove](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#remove(int) "class or interface in java.util"), [removeRange](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#removeRange(int,int) "class or interface in java.util"), [set](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#set(int,E) "class or interface in java.util"), [subList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#subList(int,int) "class or interface in java.util")`
    
    ### Methods inherited from class java.util.[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")
    
    `[addAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#addAll(java.util.Collection) "class or interface in java.util"), [contains](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#contains(java.lang.Object) "class or interface in java.util"), [containsAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#containsAll(java.util.Collection) "class or interface in java.util"), [remove](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#remove(java.lang.Object) "class or interface in java.util"), [removeAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#removeAll(java.util.Collection) "class or interface in java.util"), [retainAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#retainAll(java.util.Collection) "class or interface in java.util"), [toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#toArray(T%5B%5D) "class or interface in java.util"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#toString() "class or interface in java.util")`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface java.util.[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")
    
    `[parallelStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#parallelStream() "class or interface in java.util"), [removeIf](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#removeIf(java.util.function.Predicate) "class or interface in java.util"), [stream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#stream() "class or interface in java.util"), [toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#toArray(java.util.function.IntFunction) "class or interface in java.util")`
    
    ### Methods inherited from interface java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")
    
    `[forEach](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#forEach(java.util.function.Consumer) "class or interface in java.lang")`
    
    ### Methods inherited from interface java.util.[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")
    
    `[addAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#addAll(java.util.Collection) "class or interface in java.util"), [contains](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#contains(java.lang.Object) "class or interface in java.util"), [containsAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#containsAll(java.util.Collection) "class or interface in java.util"), [remove](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#remove(java.lang.Object) "class or interface in java.util"), [removeAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#removeAll(java.util.Collection) "class or interface in java.util"), [replaceAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#replaceAll(java.util.function.UnaryOperator) "class or interface in java.util"), [retainAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#retainAll(java.util.Collection) "class or interface in java.util"), [sort](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#sort(java.util.Comparator) "class or interface in java.util"), [spliterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#spliterator() "class or interface in java.util"), [toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#toArray(T%5B%5D) "class or interface in java.util")`
    

*   Field Details
    -------------
    
    *   ### writeLocker
        
        public final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") writeLocker
        
    
*   Constructor Details
    -------------------
    
    *   ### FastList
        
        public FastList([Class](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Class.html "class or interface in java.lang")<[E](FastList.html "type parameter in FastList")\> type)
        
    *   ### FastList
        
        public FastList([E](FastList.html "type parameter in FastList")\[\] array)
        
    
*   Method Details
    --------------
    
    *   ### getState
        
        public [FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")\> getState()
        
    *   ### setState
        
        public void setState([FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")\> newState)
        
    *   ### optimize
        
        public void optimize()
        
    *   ### isEmpty
        
        public boolean isEmpty()
        
        Specified by:
        
        `[isEmpty](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#isEmpty() "class or interface in java.util")` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[isEmpty](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#isEmpty() "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Overrides:
        
        `[isEmpty](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#isEmpty() "class or interface in java.util")` in class `[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
    *   ### size
        
        public int size()
        
        Specified by:
        
        `[size](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#size() "class or interface in java.util")` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[size](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#size() "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[size](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#size() "class or interface in java.util")` in class `[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
    *   ### get
        
        public [E](FastList.html "type parameter in FastList") get(int index)
        
        Specified by:
        
        `[get](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#get(int) "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[get](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#get(int) "class or interface in java.util")` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
    *   ### iterator
        
        public [Iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Iterator.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")\> iterator()
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#iterator() "class or interface in java.util")` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html#iterator() "class or interface in java.lang")` in interface `[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#iterator() "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Overrides:
        
        `[iterator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#iterator() "class or interface in java.util")` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
    *   ### add
        
        public void add(int index, [E](FastList.html "type parameter in FastList") element)
        
        Specified by:
        
        `[add](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#add(int,E) "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Overrides:
        
        `[add](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#add(int,E) "class or interface in java.util")` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
    *   ### clear
        
        public void clear()
        
        Specified by:
        
        `[clear](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#clear() "class or interface in java.util")` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[clear](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#clear() "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Overrides:
        
        `[clear](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html#clear() "class or interface in java.util")` in class `[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
    *   ### getStateAndClear
        
        public [FastList.State](FastList.State.html "class in i4Utils")<[E](FastList.html "type parameter in FastList")\> getStateAndClear()
        
    *   ### toArray
        
        public [E](FastList.html "type parameter in FastList")\[\] toArray()
        
        Specified by:
        
        `[toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html#toArray() "class or interface in java.util")` in interface `[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Specified by:
        
        `[toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html#toArray() "class or interface in java.util")` in interface `[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`
        
        Overrides:
        
        `[toArray](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html#toArray() "class or interface in java.util")` in class `[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")<[E](FastList.html "type parameter in FastList")>`