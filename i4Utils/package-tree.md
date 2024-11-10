Hierarchy For Package i4Utils
=============================

Package Hierarchies:

*   [All Packages](../overview-tree.html)

Class Hierarchy
---------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    *   java.util.[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")<E> (implements java.util.[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<E>)
        *   java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<E> (implements java.util.[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<E>)
            *   i4Utils.[FastList](FastList.html "class in i4Utils")<E>
    *   i4Utils.[FastList.State](FastList.State.html "class in i4Utils")<E> (implements java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<T>)
        *   i4Utils.[FastList.AddState](FastList.AddState.html "class in i4Utils")<E>
        *   i4Utils.[FastList.ArrayState](FastList.ArrayState.html "class in i4Utils")<E>
        *   i4Utils.[FastList.EmptyState](FastList.EmptyState.html "class in i4Utils")<E>
        *   i4Utils.[FastList.RemoveByIndexState](FastList.RemoveByIndexState.html "class in i4Utils")<E>
    *   i4Utils.[IO](IO.html "class in i4Utils")
    *   i4Utils.[MutableCharArray](MutableCharArray.html "class in i4Utils")
    *   i4Utils.[OS](OS.html "class in i4Utils")
    *   i4Utils.[Str](Str.html "class in i4Utils")
    *   i4Utils.[SyncVar](SyncVar.html "class in i4Utils")<T>

Interface Hierarchy
-------------------

*   i4Utils.[IDestructor](IDestructor.html "interface in i4Utils")
*   i4Utils.[Runnable1a](Runnable1a.html "interface in i4Utils")<A1>

Enum Class Hierarchy
--------------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    *   java.lang.[Enum](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang")<E> (implements java.lang.[Comparable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html "class or interface in java.lang")<T>, java.lang.constant.[Constable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/constant/Constable.html "class or interface in java.lang.constant"), java.io.[Serializable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Serializable.html "class or interface in java.io"))
        *   i4Utils.[OS.Theme](OS.Theme.html "enum class in i4Utils")