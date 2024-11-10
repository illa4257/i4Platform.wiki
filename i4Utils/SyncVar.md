Package [i4Utils](package-summary.html)

Class SyncVar<T>
================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Utils.SyncVar<T>

* * *

public class SyncVar<T> extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")`
    
    `[locker](#locker)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[SyncVar](#%3Cinit%3E())()`
    
    `[SyncVar](#%3Cinit%3E(T))([T](SyncVar.html "type parameter in SyncVar") value)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `[T](SyncVar.html "type parameter in SyncVar")`
    
    `[get](#get())()`
    
    `[T](SyncVar.html "type parameter in SyncVar")`
    
    `[get](#get(T))([T](SyncVar.html "type parameter in SyncVar") alt)`
    
    `[T](SyncVar.html "type parameter in SyncVar")`
    
    `[getAndSet](#getAndSet(T))([T](SyncVar.html "type parameter in SyncVar") value)`
    
    `void`
    
    `[set](#set(T))([T](SyncVar.html "type parameter in SyncVar") value)`
    
    `void`
    
    `[setIfNull](#setIfNull(T))([T](SyncVar.html "type parameter in SyncVar") newValue)`
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[toString](#toString())()`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### locker
        
        public final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") locker
        
    
*   Constructor Details
    -------------------
    
    *   ### SyncVar
        
        public SyncVar()
        
    *   ### SyncVar
        
        public SyncVar([T](SyncVar.html "type parameter in SyncVar") value)
        
    
*   Method Details
    --------------
    
    *   ### set
        
        public void set([T](SyncVar.html "type parameter in SyncVar") value)
        
    *   ### setIfNull
        
        public void setIfNull([T](SyncVar.html "type parameter in SyncVar") newValue)
        
    *   ### getAndSet
        
        public [T](SyncVar.html "type parameter in SyncVar") getAndSet([T](SyncVar.html "type parameter in SyncVar") value)
        
    *   ### get
        
        public [T](SyncVar.html "type parameter in SyncVar") get()
        
    *   ### get
        
        public [T](SyncVar.html "type parameter in SyncVar") get([T](SyncVar.html "type parameter in SyncVar") alt)
        
        Parameters:
        
        `alt` - Alternative object
        
        Returns:
        
        Returns value. If the value is null, it will return alt
        
    *   ### toString
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") toString()
        
        Overrides:
        
        `[toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang")` in class `[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")`