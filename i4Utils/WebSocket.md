Package [i4Utils.web](package-summary.html)

Class WebSocket
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Utils.web.WebStream](WebStream.html "class in i4Utils.web")

i4Utils.web.WebSocket

All Implemented Interfaces:

`[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html "class or interface in java.lang")`

* * *

public class WebSocket extends [WebStream](WebStream.html "class in i4Utils.web")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Map](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html "class or interface in java.util")<[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang"),[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")>`
    
    `[headers](#headers)`
    
    `final int`
    
    `[responseCode](#responseCode)`
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[responseStatus](#responseStatus)`
    
    ### Fields inherited from class i4Utils.web.[WebStream](WebStream.html "class in i4Utils.web")
    
    `[charset](WebStream.html#charset), [inputStream](WebStream.html#inputStream), [outputStream](WebStream.html#outputStream), [socket](WebStream.html#socket)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[WebSocket](#%3Cinit%3E(i4Utils.web.WebStream))([WebStream](WebStream.html "class in i4Utils.web") stream)`
    
    `[WebSocket](#%3Cinit%3E(java.net.Socket))([Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html "class or interface in java.net") socket)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[WebInputStream](WebInputStream.html "class in i4Utils.web")`
    
    `[getInputStream](#getInputStream())()`
    
    ### Methods inherited from class i4Utils.web.[WebStream](WebStream.html "class in i4Utils.web")
    
    `[close](WebStream.html#close()), [flush](WebStream.html#flush()), [readChar](WebStream.html#readChar()), [readStr](WebStream.html#readStr(char,int)), [readStrLn](WebStream.html#readStrLn(char,int)), [readStrLn](WebStream.html#readStrLn(int)), [skipSpaces](WebStream.html#skipSpaces(int)), [write](WebStream.html#write(byte%5B%5D)), [write](WebStream.html#write(char%5B%5D)), [write](WebStream.html#write(java.lang.String))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### responseCode
        
        public final int responseCode
        
    *   ### responseStatus
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") responseStatus
        
    *   ### headers
        
        public final [Map](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html "class or interface in java.util")<[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang"),[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")\> headers
        
    
*   Constructor Details
    -------------------
    
    *   ### WebSocket
        
        public WebSocket([Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html "class or interface in java.net") socket) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")`
        
    *   ### WebSocket
        
        public WebSocket([WebStream](WebStream.html "class in i4Utils.web") stream) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html "class or interface in java.io")`
        
    
*   Method Details
    --------------
    
    *   ### getInputStream
        
        public [WebInputStream](WebInputStream.html "class in i4Utils.web") getInputStream()