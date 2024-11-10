Package [i4Utils.web](package-summary)

Class WebStream
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.web.WebStream

All Implemented Interfaces:

`[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html)`

Direct Known Subclasses:

`[WebSocket](WebSocket)`

* * *

public class WebStream extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) implements [AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [SyncVar](SyncVar)<[Charset](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/charset/Charset.html)>`
    
    `[charset](#charset)`
    
    `protected final [InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html)`
    
    `[inputStream](#inputStream)`
    
    `final [OutputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html)`
    
    `[outputStream](#outputStream)`
    
    `final [Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html)`
    
    `[socket](#socket)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[WebStream](#%3Cinit%3E(java.net.Socket))([Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html) socket)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[close](#close())()`
    
    `void`
    
    `[flush](#flush())()`
    
    `protected char`
    
    `[readChar](#readChar())()`
    
    `protected [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[readStr](#readStr(char,int))(char ch, int max)`
    
    `protected [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[readStrLn](#readStrLn(char,int))(char ch, int max)`
    
    `protected [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[readStrLn](#readStrLn(int))(int max)`
    
    `protected void`
    
    `[skipSpaces](#skipSpaces(int))(int max)`
    
    `void`
    
    `[write](#write(byte%5B%5D))(byte[] bytes)`
    
    `void`
    
    `[write](#write(char%5B%5D))(char[] chars)`
    
    `void`
    
    `[write](#write(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) string)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### socket
        
        public final [Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html) socket
        
    *   ### outputStream
        
        public final [OutputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html) outputStream
        
    *   ### inputStream
        
        protected final [InputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/InputStream.html) inputStream
        
    *   ### charset
        
        public final [SyncVar](SyncVar)<[Charset](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/charset/Charset.html)\> charset
        
    
*   Constructor Details
    -------------------
    
    *   ### WebStream
        
        public WebStream([Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html) socket) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    
*   Method Details
    --------------
    
    *   ### write
        
        public void write([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) string) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### write
        
        public void write(char\[\] chars) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### write
        
        public void write(byte\[\] bytes) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### flush
        
        public void flush() throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### readChar
        
        protected char readChar() throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### readStr
        
        protected [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) readStr(char ch, int max) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### readStrLn
        
        protected [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) readStrLn(int max) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### readStrLn
        
        protected [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) readStrLn(char ch, int max) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### skipSpaces
        
        protected void skipSpaces(int max) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### close
        
        public void close() throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Specified by:
        
        `[close](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html#close())` in interface `[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html)`
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`