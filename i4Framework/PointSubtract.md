Package [i4Framework.base.points](package-summary.html)

Class PointSubtract
===================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.points.Point](Point.html "class in i4Framework.base.points")

i4Framework.base.points.PointSubtract

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class PointSubtract extends [Point](Point.html "class in i4Framework.base.points")

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[PointSubtract](#%3Cinit%3E(i4Framework.base.points.Point,i4Framework.base.points.Point))([Point](Point.html "class in i4Framework.base.points") point1, [Point](Point.html "class in i4Framework.base.points") point2)`
    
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
    
    `[setPoint1](#setPoint1(i4Framework.base.points.Point))([Point](Point.html "class in i4Framework.base.points") newPoint)`
    
    `void`
    
    `[setPoint2](#setPoint2(i4Framework.base.points.Point))([Point](Point.html "class in i4Framework.base.points") newPoint)`
    
    ### Methods inherited from class i4Framework.base.points.[Point](Point.html "class in i4Framework.base.points")
    
    `[addLinkNumber](Point.html#addLinkNumber()), [calcFloat](Point.html#calcFloat()), [calcInt](Point.html#calcInt()), [decLinkNumber](Point.html#decLinkNumber()), [fireAll](Point.html#fireAll()), [getLinkNumber](Point.html#getLinkNumber()), [reset](Point.html#reset()), [silentReset](Point.html#silentReset()), [subscribe](Point.html#subscribe(java.lang.Runnable)), [unsubscribe](Point.html#unsubscribe(java.lang.Runnable))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Constructor Details
    -------------------
    
    *   ### PointSubtract
        
        public PointSubtract([Point](Point.html "class in i4Framework.base.points") point1, [Point](Point.html "class in i4Framework.base.points") point2)
        
    
*   Method Details
    --------------
    
    *   ### setPoint1
        
        public void setPoint1([Point](Point.html "class in i4Framework.base.points") newPoint)
        
    *   ### setPoint2
        
        public void setPoint2([Point](Point.html "class in i4Framework.base.points") newPoint)
        
    *   ### calc
        
        protected float calc()
        
        Specified by:
        
        `[calc](Point.html#calc())` in class `[Point](Point.html "class in i4Framework.base.points")`
        
    *   ### onConstruct
        
        public void onConstruct()
        
    *   ### onDestruct
        
        public void onDestruct()