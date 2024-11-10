Package [i4Utils](package-summary)

Class Str
=========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.Str

* * *

public class Str extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[CHARS_EN_LOW](#CHARS_EN_LOW)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[CHARS_EN_UP](#CHARS_EN_UP)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[CHARS_NUMS](#CHARS_NUMS)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[URI_CHARS](#URI_CHARS)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[UTF_8](#UTF_8)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Str](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[encodeURI](#encodeURI(java.lang.String,boolean))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) uri, boolean isQuery)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### CHARS\_NUMS
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) CHARS\_NUMS
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.Str.CHARS_NUMS)
        
    *   ### CHARS\_EN\_LOW
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) CHARS\_EN\_LOW
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.Str.CHARS_EN_LOW)
        
    *   ### CHARS\_EN\_UP
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) CHARS\_EN\_UP
        
    *   ### UTF\_8
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) UTF\_8
        
    *   ### URI\_CHARS
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) URI\_CHARS
        
    
*   Constructor Details
    -------------------
    
    *   ### Str
        
        public Str()
        
    
*   Method Details
    --------------
    
    *   ### encodeURI
        
        public static [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) encodeURI([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) uri, boolean isQuery) throws [UnsupportedEncodingException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/UnsupportedEncodingException.html)
        
        Throws:
        
        `[UnsupportedEncodingException](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/UnsupportedEncodingException.html)`