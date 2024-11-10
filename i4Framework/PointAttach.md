Package [i4Framework.base.points](package-summary.html)

Class PointAttach
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Framework.base.points.Point](Point.html "class in i4Framework.base.points")

i4Framework.base.points.PointAttach

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class PointAttach extends [Point](Point.html "class in i4Framework.base.points")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final float`
    
    `[value](#value)`
    
    `static final [PointAttach](PointAttach.html "class in i4Framework.base.points")`
    
    `[ZERO](#ZERO)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[PointAttach](#%3Cinit%3E(float,i4Framework.base.points.Point))(float value, [Point](Point.html "class in i4Framework.base.points") point)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `protected float`
    
    `[calc](#calc())()`
    
    `[Point](Point.html "class in i4Framework.base.points")`
    
    `[getPoint](#getPoint())()`
    
    `void`
    
    `[onConstruct](#onConstruct())()`
    
    `void`
    
    `[onDestruct](#onDestruct())()`
    
    `void`
    
    `[reset](#reset())()`
    
    `void`
    
    `[setPoint](#setPoint(i4Framework.base.points.Point))([Point](Point.html "class in i4Framework.base.points") newPoint)`
    
    ### Methods inherited from class i4Framework.base.points.[Point](Point.html "class in i4Framework.base.points")
    
    `[addLinkNumber](Point.html#addLinkNumber()), [calcFloat](Point.html#calcFloat()), [calcInt](Point.html#calcInt()), [decLinkNumber](Point.html#decLinkNumber()), [fireAll](Point.html#fireAll()), [getLinkNumber](Point.html#getLinkNumber()), [silentReset](Point.html#silentReset()), [subscribe](Point.html#subscribe(java.lang.Runnable)), [unsubscribe](Point.html#unsubscribe(java.lang.Runnable))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### ZERO
        
        public static final [PointAttach](PointAttach.html "class in i4Framework.base.points") ZERO
        
    *   ### value
        
        public final float value
        
    
*   Constructor Details
    -------------------
    
    *   ### PointAttach
        
        public PointAttach(float value, [Point](Point.html "class in i4Framework.base.points") point)
        
    
*   Method Details
    --------------
    
    *   ### getPoint
        
        public [Point](Point.html "class in i4Framework.base.points") getPoint()
        
    *   ### setPoint
        
        public void setPoint([Point](Point.html "class in i4Framework.base.points") newPoint)
        
    *   ### reset
        
        public void reset()
        
        Overrides:
        
        `[reset](Point.html#reset())` in class `[Point](Point.html "class in i4Framework.base.points")`
        
    *   ### calc
        
        protected float calc()
        
        Specified by:
        
        `[calc](Point.html#calc())` in class `[Point](Point.html "class in i4Framework.base.points")`
        
    *   ### onConstruct
        
        public void onConstruct()
        
    *   ### onDestruct
        
        public void onDestruct()