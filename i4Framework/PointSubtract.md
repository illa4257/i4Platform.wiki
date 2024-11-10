Package [i4Framework.base.points](package-summary)

Class PointSubtract
===================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.points.Point](Point)

i4Framework.base.points.PointSubtract

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class PointSubtract extends [Point](Point)

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[PointSubtract](#%3Cinit%3E(i4Framework.base.points.Point,i4Framework.base.points.Point))([Point](Point) point1, [Point](Point) point2)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `protected float`
    
    `[calc](#calc())()`
    
    `void`
    
    `[onConstruct](#onConstruct())()`
    
    `void`
    
    `[onDestruct](#onDestruct())()`
    
    `void`
    
    `[setPoint1](#setPoint1(i4Framework.base.points.Point))([Point](Point) newPoint)`
    
    `void`
    
    `[setPoint2](#setPoint2(i4Framework.base.points.Point))([Point](Point) newPoint)`
    
    ### Methods inherited from class i4Framework.base.points.[Point](Point)
    
    `[addLinkNumber](Point#addLinkNumber()), [calcFloat](Point#calcFloat()), [calcInt](Point#calcInt()), [decLinkNumber](Point#decLinkNumber()), [fireAll](Point#fireAll()), [getLinkNumber](Point#getLinkNumber()), [reset](Point#reset()), [silentReset](Point#silentReset()), [subscribe](Point#subscribe(java.lang.Runnable)), [unsubscribe](Point#unsubscribe(java.lang.Runnable))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### PointSubtract
        
        public PointSubtract([Point](Point) point1, [Point](Point) point2)
        
    
*   Method Details
    --------------
    
    *   ### setPoint1
        
        public void setPoint1([Point](Point) newPoint)
        
    *   ### setPoint2
        
        public void setPoint2([Point](Point) newPoint)
        
    *   ### calc
        
        protected float calc()
        
        Specified by:
        
        `[calc](Point#calc())` in class `[Point](Point)`
        
    *   ### onConstruct
        
        public void onConstruct()
        
    *   ### onDestruct
        
        public void onDestruct()