Package [i4Utils.web](package-summary)

Class WebSocket
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Utils.web.WebStream](WebStream)

i4Utils.web.WebSocket

All Implemented Interfaces:

`[AutoCloseable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/AutoCloseable.html)`

* * *

public class WebSocket extends [WebStream](WebStream)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Map](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html)<[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html),[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)>`
    
    `[headers](#headers)`
    
    `final int`
    
    `[responseCode](#responseCode)`
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[responseStatus](#responseStatus)`
    
    ### Fields inherited from class i4Utils.web.[WebStream](WebStream)
    
    `[charset](WebStream#charset), [inputStream](WebStream#inputStream), [outputStream](WebStream#outputStream), [socket](WebStream#socket)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[WebSocket](#%3Cinit%3E(i4Utils.web.WebStream))([WebStream](WebStream) stream)`
    
    `[WebSocket](#%3Cinit%3E(java.net.Socket))([Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html) socket)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[WebInputStream](WebInputStream)`
    
    `[getInputStream](#getInputStream())()`
    
    ### Methods inherited from class i4Utils.web.[WebStream](WebStream)
    
    `[close](WebStream#close()), [flush](WebStream#flush()), [readChar](WebStream#readChar()), [readStr](WebStream#readStr(char,int)), [readStrLn](WebStream#readStrLn(char,int)), [readStrLn](WebStream#readStrLn(int)), [skipSpaces](WebStream#skipSpaces(int)), [write](WebStream#write(byte%5B%5D)), [write](WebStream#write(char%5B%5D)), [write](WebStream#write(java.lang.String))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### responseCode
        
        public final int responseCode
        
    *   ### responseStatus
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) responseStatus
        
    *   ### headers
        
        public final [Map](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html)<[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html),[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)\> headers
        
    
*   Constructor Details
    -------------------
    
    *   ### WebSocket
        
        public WebSocket([Socket](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/Socket.html) socket) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    *   ### WebSocket
        
        public WebSocket([WebStream](WebStream) stream) throws [IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)
        
        Throws:
        
        `[IOException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/IOException.html)`
        
    
*   Method Details
    --------------
    
    *   ### getInputStream
        
        public [WebInputStream](WebInputStream) getInputStream()