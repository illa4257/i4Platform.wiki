Package [i4Utils.web](package-summary)

Class i4URI
===========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.web.i4URI

* * *

public class i4URI extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[domain](#domain)`
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[path](#path)`
    
    `final int`
    
    `[port](#port)`
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[scheme](#scheme)`
    
    `final char[][]`
    
    `[userInfo](#userInfo)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[i4URI](#%3Cinit%3E(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) uri)`
    
    `[i4URI](#%3Cinit%3E(java.lang.String,char%5B%5D%5B%5D,java.lang.String,int,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme, char[][] userInfo, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain, int port, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path)`
    
    `[i4URI](#%3Cinit%3E(java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) uri, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) defaultScheme)`
    
    `[i4URI](#%3Cinit%3E(java.lang.String,java.lang.String,int,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain, int port, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path)`
    
    `[i4URI](#%3Cinit%3E(java.lang.String,java.lang.String,java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path)`
    
    `[i4URI](#%3Cinit%3E(java.net.URI))([URI](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/URI.html) uri)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `boolean`
    
    `[equals](#equals(java.lang.Object))([Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) o)`
    
    `int`
    
    `[hashCode](#hashCode())()`
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[toString](#toString())()`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### port
        
        public final int port
        
    *   ### scheme
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme
        
    *   ### domain
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain
        
    *   ### path
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path
        
    *   ### userInfo
        
        public final char\[\]\[\] userInfo
        
    
*   Constructor Details
    -------------------
    
    *   ### i4URI
        
        public i4URI([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme, char\[\]\[\] userInfo, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain, int port, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path)
        
    *   ### i4URI
        
        public i4URI([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain, int port, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path)
        
    *   ### i4URI
        
        public i4URI([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) scheme, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) domain, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) path)
        
    *   ### i4URI
        
        public i4URI([URI](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/net/URI.html) uri)
        
    *   ### i4URI
        
        public i4URI([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) uri, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) defaultScheme)
        
    *   ### i4URI
        
        public i4URI([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) uri)
        
    
*   Method Details
    --------------
    
    *   ### equals
        
        public boolean equals([Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) o)
        
        Overrides:
        
        `[equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object))` in class `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`
        
    *   ### hashCode
        
        public int hashCode()
        
        Overrides:
        
        `[hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode())` in class `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`
        
    *   ### toString
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) toString()
        
        Overrides:
        
        `[toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString())` in class `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`