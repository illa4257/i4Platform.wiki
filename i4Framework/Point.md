Package [i4Framework.base.points](package-summary.html)

Class Point
===========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Framework.base.points.Point

All Implemented Interfaces:

`i4Utils.IDestructor`

Direct Known Subclasses:

`[PointAttach](PointAttach.html "class in i4Framework.base.points")`, `[PointSet](PointSet.html "class in i4Framework.base.points")`, `[PointSubtract](PointSubtract.html "class in i4Framework.base.points")`

* * *

public abstract class Point extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") implements i4Utils.IDestructor

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Point](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsAbstract MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `int`
    
    `[addLinkNumber](#addLinkNumber())()`
    
    `protected abstract float`
    
    `[calc](#calc())()`
    
    `float`
    
    `[calcFloat](#calcFloat())()`
    
    `int`
    
    `[calcInt](#calcInt())()`
    
    `int`
    
    `[decLinkNumber](#decLinkNumber())()`
    
    `void`
    
    `[fireAll](#fireAll())()`
    
    `int`
    
    `[getLinkNumber](#getLinkNumber())()`
    
    `void`
    
    `[reset](#reset())()`
    
    `void`
    
    `[silentReset](#silentReset())()`
    
    `boolean`
    
    `[subscribe](#subscribe(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") listener)`
    
    `boolean`
    
    `[unsubscribe](#unsubscribe(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") listener)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, onConstruct, onDestruct, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### Point
        
        public Point()
        
    
*   Method Details
    --------------
    
    *   ### silentReset
        
        public void silentReset()
        
    *   ### reset
        
        public void reset()
        
    *   ### fireAll
        
        public void fireAll()
        
    *   ### subscribe
        
        public boolean subscribe([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") listener)
        
    *   ### unsubscribe
        
        public boolean unsubscribe([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html "class or interface in java.lang") listener)
        
    *   ### calc
        
        protected abstract float calc()
        
    *   ### calcFloat
        
        public float calcFloat()
        
    *   ### calcInt
        
        public int calcInt()
        
    *   ### getLinkNumber
        
        public int getLinkNumber()
        
        Specified by:
        
        `getLinkNumber` in interface `i4Utils.IDestructor`
        
    *   ### addLinkNumber
        
        public int addLinkNumber()
        
        Specified by:
        
        `addLinkNumber` in interface `i4Utils.IDestructor`
        
    *   ### decLinkNumber
        
        public int decLinkNumber()
        
        Specified by:
        
        `decLinkNumber` in interface `i4Utils.IDestructor`