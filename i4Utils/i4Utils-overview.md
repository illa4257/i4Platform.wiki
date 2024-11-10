Hierarchy For All Packages
==========================

Package Hierarchies:

*   [i4Utils](package-tree),
*   [i4Utils.logger](package-tree),
*   [i4Utils.themeDetectors](package-tree),
*   [i4Utils.web](package-tree)

Class Hierarchy
---------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    *   java.util.[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html)<E> (implements java.util.[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html)<E>)
        *   java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html)<E> (implements java.util.[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html)<E>)
            *   i4Utils.[FastList](FastList)<E>
    *   i4Utils.themeDetectors.[DBusThemeDetector](DBusThemeDetector) (implements i4Utils.themeDetectors.[IThemeDetector](IThemeDetector))
    *   i4Utils.logger.[ErrorCollector](ErrorCollector) (implements i4Utils.logger.[LogHandler](LogHandler))
    *   i4Utils.[FastList.State](FastList.State)<E> (implements java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html)<T>)
        *   i4Utils.[FastList.AddState](FastList.AddState)<E>
        *   i4Utils.[FastList.ArrayState](FastList.ArrayState)<E>
        *   i4Utils.[FastList.EmptyState](FastList.EmptyState)<E>
        *   i4Utils.[FastList.RemoveByIndexState](FastList.RemoveByIndexState)<E>
    *   i4Utils.logger.[i4Logger](i4Logger) (implements i4Utils.logger.[LogHandler](LogHandler))
    *   i4Utils.web.[i4URI](i4URI)
    *   java.io.[InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html) (implements java.io.[Closeable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Closeable.html))
        *   i4Utils.web.[WebInputStream](WebInputStream)
            *   i4Utils.web.[WebInputStream.Chunked](WebInputStream.Chunked)
            *   i4Utils.web.[WebInputStream.LongPolling](WebInputStream.LongPolling)
    *   i4Utils.[IO](IO)
    *   i4Utils.[MutableCharArray](MutableCharArray)
    *   i4Utils.[OS](OS)
    *   i4Utils.logger.[PrintStreamLogHandler](PrintStreamLogHandler) (implements i4Utils.logger.[LogHandler](LogHandler))
        *   i4Utils.logger.[AnsiColoredPrintStreamLogHandler](AnsiColoredPrintStreamLogHandler) (implements i4Utils.logger.[LogHandler](LogHandler))
    *   i4Utils.[Str](Str)
    *   i4Utils.[SyncVar](SyncVar)<T>
    *   i4Utils.web.[WebBuilder](WebBuilder)
    *   i4Utils.web.[WebStream](WebStream) (implements java.lang.[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html))
        *   i4Utils.web.[WebSocket](WebSocket)

Interface Hierarchy
-------------------

*   i4Utils.[IDestructor](IDestructor)
*   i4Utils.themeDetectors.[IThemeDetector](IThemeDetector)
*   i4Utils.logger.[LogHandler](LogHandler)
*   i4Utils.[Runnable1a](Runnable1a)<A1>

Enum Class Hierarchy
--------------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    *   java.lang.[Enum](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Enum.html)<E> (implements java.lang.[Comparable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html)<T>, java.lang.constant.[Constable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/constant/Constable.html), java.io.[Serializable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Serializable.html))
        *   i4Utils.logger.[Level](Level)
        *   i4Utils.[OS.Theme](OS.Theme)