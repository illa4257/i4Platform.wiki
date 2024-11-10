Package [i4Framework.base.points](package-summary)

Class Point
===========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Framework.base.points.Point

All Implemented Interfaces:

`i4Utils.IDestructor`

Direct Known Subclasses:

`[PointAttach](PointAttach)`, `[PointSet](PointSet)`, `[PointSubtract](PointSubtract)`

* * *

public abstract class Point extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) implements i4Utils.IDestructor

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
    
    `[subscribe](#subscribe(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) listener)`
    
    `boolean`
    
    `[unsubscribe](#unsubscribe(java.lang.Runnable))([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) listener)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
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
        
        public boolean subscribe([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) listener)
        
    *   ### unsubscribe
        
        public boolean unsubscribe([Runnable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Runnable.html) listener)
        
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