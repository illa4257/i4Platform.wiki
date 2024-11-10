Package [i4Utils.web](package-summary.html)

Class WebInputStream
====================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[java.io.InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")

i4Utils.web.WebInputStream

All Implemented Interfaces:

`[Closeable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Closeable.html "class or interface in java.io")`, `[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html "class or interface in java.lang")`

Direct Known Subclasses:

`[WebInputStream.Chunked](WebInputStream.Chunked.html "class in i4Utils.web")`, `[WebInputStream.LongPolling](WebInputStream.LongPolling.html "class in i4Utils.web")`

* * *

public abstract class WebInputStream extends [InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static class`
    
    `[WebInputStream.Chunked](WebInputStream.Chunked.html "class in i4Utils.web")`
    
    `static class`
    
    `[WebInputStream.LongPolling](WebInputStream.LongPolling.html "class in i4Utils.web")`
    
*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `protected final [InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")`
    
    `[inputStream](#inputStream)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[WebInputStream](#%3Cinit%3E(java.io.InputStream))([InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io") inputStream)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[close](#close())()`
    
    `int`
    
    `[read](#read())()`
    
    `int`
    
    `[read](#read(byte%5B%5D,int,int))(byte[] bytes, int i, int i1)`
    
    ### Methods inherited from class java.io.[InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")
    
    `[available](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#available() "class or interface in java.io"), [mark](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#mark(int) "class or interface in java.io"), [markSupported](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#markSupported() "class or interface in java.io"), [nullInputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#nullInputStream() "class or interface in java.io"), [read](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#read(byte%5B%5D) "class or interface in java.io"), [readAllBytes](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#readAllBytes() "class or interface in java.io"), [readNBytes](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#readNBytes(byte%5B%5D,int,int) "class or interface in java.io"), [readNBytes](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#readNBytes(int) "class or interface in java.io"), [reset](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#reset() "class or interface in java.io"), [skip](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#skip(long) "class or interface in java.io"), [skipNBytes](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#skipNBytes(long) "class or interface in java.io"), [transferTo](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#transferTo(java.io.OutputStream) "class or interface in java.io")`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### inputStream
        
        protected final [InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io") inputStream
        
    
*   Constructor Details
    -------------------
    
    *   ### WebInputStream
        
        public WebInputStream([InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io") inputStream)
        
    
*   Method Details
    --------------
    
    *   ### read
        
        public int read() throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")
        
        Specified by:
        
        `[read](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#read() "class or interface in java.io")` in class `[InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")`
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")`
        
    *   ### read
        
        public int read(byte\[\] bytes, int i, int i1) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")
        
        Overrides:
        
        `[read](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#read(byte%5B%5D,int,int) "class or interface in java.io")` in class `[InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")`
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")`
        
    *   ### close
        
        public void close() throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")
        
        Specified by:
        
        `[close](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html#close() "class or interface in java.lang")` in interface `[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html "class or interface in java.lang")`
        
        Specified by:
        
        `[close](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Closeable.html#close() "class or interface in java.io")` in interface `[Closeable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/Closeable.html "class or interface in java.io")`
        
        Overrides:
        
        `[close](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html#close() "class or interface in java.io")` in class `[InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html "class or interface in java.io")`
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")`