Hierarchy For Package i4Utils
=============================

Package Hierarchies:

*   [All Packages](overview-tree)

Class Hierarchy
---------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    *   java.util.[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)<E> (implements java.util.[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<E>)
        *   java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<E> (implements java.util.[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<E>)
            *   i4Utils.[FastList](FastList)<E>
    *   i4Utils.[FastList.State](FastList.State)<E> (implements java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<T>)
        *   i4Utils.[FastList.AddState](FastList.AddState)<E>
        *   i4Utils.[FastList.ArrayState](FastList.ArrayState)<E>
        *   i4Utils.[FastList.EmptyState](FastList.EmptyState)<E>
        *   i4Utils.[FastList.RemoveByIndexState](FastList.RemoveByIndexState)<E>
    *   i4Utils.[IO](IO)
    *   i4Utils.[MutableCharArray](MutableCharArray)
    *   i4Utils.[OS](OS)
    *   i4Utils.[Str](Str)
    *   i4Utils.[SyncVar](SyncVar)<T>

Interface Hierarchy
-------------------

*   i4Utils.[IDestructor](IDestructor)
*   i4Utils.[Runnable1a](Runnable1a)<A1>

Enum Class Hierarchy
--------------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    *   java.lang.[Enum](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Enum.html)<E> (implements java.lang.[Comparable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html)<T>, java.lang.constant.[Constable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/constant/Constable.html), java.io.[Serializable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Serializable.html))
        *   i4Utils.[OS.Theme](OS.Theme)