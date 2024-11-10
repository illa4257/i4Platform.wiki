Package [i4Utils](package-summary)

Class SyncVar<T>
================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.SyncVar<T>

* * *

public class SyncVar<T> extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`
    
    `[locker](#locker)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[SyncVar](#%3Cinit%3E())()`
    
    `[SyncVar](#%3Cinit%3E(T))([T](SyncVar) value)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[T](SyncVar)`
    
    `[get](#get())()`
    
    `[T](SyncVar)`
    
    `[get](#get(T))([T](SyncVar) alt)`
    
    `[T](SyncVar)`
    
    `[getAndSet](#getAndSet(T))([T](SyncVar) value)`
    
    `void`
    
    `[set](#set(T))([T](SyncVar) value)`
    
    `void`
    
    `[setIfNull](#setIfNull(T))([T](SyncVar) newValue)`
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[toString](#toString())()`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### locker
        
        public final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) locker
        
    
*   Constructor Details
    -------------------
    
    *   ### SyncVar
        
        public SyncVar()
        
    *   ### SyncVar
        
        public SyncVar([T](SyncVar) value)
        
    
*   Method Details
    --------------
    
    *   ### set
        
        public void set([T](SyncVar) value)
        
    *   ### setIfNull
        
        public void setIfNull([T](SyncVar) newValue)
        
    *   ### getAndSet
        
        public [T](SyncVar) getAndSet([T](SyncVar) value)
        
    *   ### get
        
        public [T](SyncVar) get()
        
    *   ### get
        
        public [T](SyncVar) get([T](SyncVar) alt)
        
        Parameters:
        
        `alt` - Alternative object
        
        Returns:
        
        Returns value. If the value is null, it will return alt
        
    *   ### toString
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) toString()
        
        Overrides:
        
        `[toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString())` in class `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)`