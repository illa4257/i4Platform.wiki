Hierarchy For All Packages
==========================

Package Hierarchies:

*   [i4Utils](i4Utils/package-tree.html),
*   [i4Utils.logger](i4Utils/logger/package-tree.html),
*   [i4Utils.themeDetectors](i4Utils/themeDetectors/package-tree.html),
*   [i4Utils.web](i4Utils/web/package-tree.html)

Class Hierarchy
---------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    *   java.util.[AbstractCollection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractCollection.html "class or interface in java.util")<E> (implements java.util.[Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html "class or interface in java.util")<E>)
        *   java.util.[AbstractList](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/AbstractList.html "class or interface in java.util")<E> (implements java.util.[List](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/List.html "class or interface in java.util")<E>)
            *   i4Utils.[FastList](i4Utils/FastList.html "class in i4Utils")<E>
    *   i4Utils.themeDetectors.[DBusThemeDetector](i4Utils/themeDetectors/DBusThemeDetector.html "class in i4Utils.themeDetectors") (implements i4Utils.themeDetectors.[IThemeDetector](i4Utils/themeDetectors/IThemeDetector.html "interface in i4Utils.themeDetectors"))
    *   i4Utils.logger.[ErrorCollector](i4Utils/logger/ErrorCollector.html "class in i4Utils.logger") (implements i4Utils.logger.[LogHandler](i4Utils/logger/LogHandler.html "interface in i4Utils.logger"))
    *   i4Utils.[FastList.State](i4Utils/FastList.State.html "class in i4Utils")<E> (implements java.lang.[Iterable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Iterable.html "class or interface in java.lang")<T>)
        *   i4Utils.[FastList.AddState](i4Utils/FastList.AddState.html "class in i4Utils")<E>
        *   i4Utils.[FastList.ArrayState](i4Utils/FastList.ArrayState.html "class in i4Utils")<E>
        *   i4Utils.[FastList.EmptyState](i4Utils/FastList.EmptyState.html "class in i4Utils")<E>
        *   i4Utils.[FastList.RemoveByIndexState](i4Utils/FastList.RemoveByIndexState.html "class in i4Utils")<E>
    *   i4Utils.logger.[i4Logger](i4Utils/logger/i4Logger.html "class in i4Utils.logger") (implements i4Utils.logger.[LogHandler](i4Utils/logger/LogHandler.html "interface in i4Utils.logger"))
    *   i4Utils.web.[i4URI](i4Utils/web/i4URI.html "class in i4Utils.web")
    *   java.io.[InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io") (implements java.io.[Closeable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Closeable.html "class or interface in java.io"))
        *   i4Utils.web.[WebInputStream](i4Utils/web/WebInputStream.html "class in i4Utils.web")
            *   i4Utils.web.[WebInputStream.Chunked](i4Utils/web/WebInputStream.Chunked.html "class in i4Utils.web")
            *   i4Utils.web.[WebInputStream.LongPolling](i4Utils/web/WebInputStream.LongPolling.html "class in i4Utils.web")
    *   i4Utils.[IO](i4Utils/IO.html "class in i4Utils")
    *   i4Utils.[MutableCharArray](i4Utils/MutableCharArray.html "class in i4Utils")
    *   i4Utils.[OS](i4Utils/OS.html "class in i4Utils")
    *   i4Utils.logger.[PrintStreamLogHandler](i4Utils/logger/PrintStreamLogHandler.html "class in i4Utils.logger") (implements i4Utils.logger.[LogHandler](i4Utils/logger/LogHandler.html "interface in i4Utils.logger"))
        *   i4Utils.logger.[AnsiColoredPrintStreamLogHandler](i4Utils/logger/AnsiColoredPrintStreamLogHandler.html "class in i4Utils.logger") (implements i4Utils.logger.[LogHandler](i4Utils/logger/LogHandler.html "interface in i4Utils.logger"))
    *   i4Utils.[Str](i4Utils/Str.html "class in i4Utils")
    *   i4Utils.[SyncVar](i4Utils/SyncVar.html "class in i4Utils")<T>
    *   i4Utils.web.[WebBuilder](i4Utils/web/WebBuilder.html "class in i4Utils.web")
    *   i4Utils.web.[WebStream](i4Utils/web/WebStream.html "class in i4Utils.web") (implements java.lang.[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html "class or interface in java.lang"))
        *   i4Utils.web.[WebSocket](i4Utils/web/WebSocket.html "class in i4Utils.web")

Interface Hierarchy
-------------------

*   i4Utils.[IDestructor](i4Utils/IDestructor.html "interface in i4Utils")
*   i4Utils.themeDetectors.[IThemeDetector](i4Utils/themeDetectors/IThemeDetector.html "interface in i4Utils.themeDetectors")
*   i4Utils.logger.[LogHandler](i4Utils/logger/LogHandler.html "interface in i4Utils.logger")
*   i4Utils.[Runnable1a](i4Utils/Runnable1a.html "interface in i4Utils")<A1>

Enum Class Hierarchy
--------------------

*   java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    *   java.lang.[Enum](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang")<E> (implements java.lang.[Comparable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Comparable.html "class or interface in java.lang")<T>, java.lang.constant.[Constable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/constant/Constable.html "class or interface in java.lang.constant"), java.io.[Serializable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Serializable.html "class or interface in java.io"))
        *   i4Utils.logger.[Level](i4Utils/logger/Level.html "enum class in i4Utils.logger")
        *   i4Utils.[OS.Theme](i4Utils/OS.Theme.html "enum class in i4Utils")