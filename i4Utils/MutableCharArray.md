Package [i4Utils](package-summary)

Class MutableCharArray
======================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.MutableCharArray

* * *

public class MutableCharArray extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final int`
    
    `[pageSize](#pageSize)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[MutableCharArray](#%3Cinit%3E())()`
    
    `[MutableCharArray](#%3Cinit%3E(int))(int pageSize)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[add](#add(char))(char ch)`
    
    `void`
    
    `[add](#add(char%5B%5D))(char[] charArray)`
    
    `void`
    
    `[add](#add(char%5B%5D,int))(char[] charArray, int index)`
    
    `void`
    
    `[add](#add(char%5B%5D,int,int))(char[] charArray, int offset, int length)`
    
    `void`
    
    `[add](#add(char%5B%5D,int,int,int))(char[] charArray, int index, int offset, int length)`
    
    `void`
    
    `[add](#add(char,int))(char ch, int index)`
    
    `void`
    
    `[addDirect](#addDirect(char%5B%5D))(char[] charArray)`
    
    `void`
    
    `[addDirect](#addDirect(char%5B%5D,int))(char[] charArray, int index)`
    
    `void`
    
    `[addDirect](#addDirect(char%5B%5D,int,int))(char[] charArray, int offset, int length)`
    
    `void`
    
    `[addDirect](#addDirect(char%5B%5D,int,int,int))(char[] charArray, int index, int offset, int length)`
    
    `void`
    
    `[clear](#clear())()`
    
    `byte[]`
    
    `[getBytes](#getBytes(java.nio.charset.Charset))([Charset](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/charset/Charset.html) charset)`
    
    `char`
    
    `[getChar](#getChar(int))(int i)`
    
    Retrieves a character at a specific index.
    
    `char[]`
    
    `[getChars](#getChars())()`
    
    Returns the text contained in this MutableCharArray.
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[getString](#getString())()`
    
    Returns the text contained in this MutableCharArray.
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `void`
    
    `[remove](#remove(int))(int index)`
    
    `void`
    
    `[removeRange](#removeRange(int,int))(int from, int to)`
    
    `int`
    
    `[size](#size())()`
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[toString](#toString())()`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### pageSize
        
        public final int pageSize
        
    
*   Constructor Details
    -------------------
    
    *   ### MutableCharArray
        
        public MutableCharArray()
        
    *   ### MutableCharArray
        
        public MutableCharArray(int pageSize)
        
    
*   Method Details
    --------------
    
    *   ### isEmpty
        
        public boolean isEmpty()
        
    *   ### size
        
        public int size()
        
    *   ### clear
        
        public void clear()
        
    *   ### remove
        
        public void remove(int index)
        
    *   ### removeRange
        
        public void removeRange(int from, int to)
        
    *   ### add
        
        public void add(char ch)
        
    *   ### add
        
        public void add(char ch, int index)
        
    *   ### add
        
        public void add(char\[\] charArray)
        
    *   ### addDirect
        
        public void addDirect(char\[\] charArray)
        
    *   ### add
        
        public void add(char\[\] charArray, int offset, int length)
        
    *   ### addDirect
        
        public void addDirect(char\[\] charArray, int offset, int length)
        
    *   ### add
        
        public void add(char\[\] charArray, int index)
        
    *   ### addDirect
        
        public void addDirect(char\[\] charArray, int index)
        
    *   ### add
        
        public void add(char\[\] charArray, int index, int offset, int length)
        
    *   ### addDirect
        
        public void addDirect(char\[\] charArray, int index, int offset, int length)
        
    *   ### getChar
        
        public char getChar(int i)
        
        Retrieves a character at a specific index.
        
        Parameters:
        
        `i` - index
        
        Returns:
        
        char
        
    *   ### getChars
        
        public char\[\] getChars()
        
        Returns the text contained in this MutableCharArray. For stronger security, it is recommended that the returned character array be cleared after use by setting each character to zero.
        
    *   ### getBytes
        
        public byte\[\] getBytes([Charset](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/charset/Charset.html) charset)
        
    *   ### getString
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) getString()
        
        Returns the text contained in this MutableCharArray.
        
        Note: Not recommended for sensitive information because you can’t clear String. For sensitive information, use the [`getChars()`](#getChars()) method.
        
        Returns:
        
        String
        
    *   ### toString
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) toString()
        
        Overrides:
        
        `[toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString())` in class `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`