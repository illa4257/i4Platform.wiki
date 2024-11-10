Package [i4Framework.base.points](package-summary)

Class PointAttach
=================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Framework.base.points.Point](Point)

i4Framework.base.points.PointAttach

All Implemented Interfaces:

`i4Utils.IDestructor`

* * *

public class PointAttach extends [Point](Point)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final float`
    
    `[value](#value)`
    
    `static final [PointAttach](PointAttach)`
    
    `[ZERO](#ZERO)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[PointAttach](#%3Cinit%3E(float,i4Framework.base.points.Point))(float value, [Point](Point) point)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `protected float`
    
    `[calc](#calc())()`
    
    `[Point](Point)`
    
    `[getPoint](#getPoint())()`
    
    `void`
    
    `[onConstruct](#onConstruct())()`
    
    `void`
    
    `[onDestruct](#onDestruct())()`
    
    `void`
    
    `[reset](#reset())()`
    
    `void`
    
    `[setPoint](#setPoint(i4Framework.base.points.Point))([Point](Point) newPoint)`
    
    ### Methods inherited from class i4Framework.base.points.[Point](Point)
    
    `[addLinkNumber](Point#addLinkNumber()), [calcFloat](Point#calcFloat()), [calcInt](Point#calcInt()), [decLinkNumber](Point#decLinkNumber()), [fireAll](Point#fireAll()), [getLinkNumber](Point#getLinkNumber()), [silentReset](Point#silentReset()), [subscribe](Point#subscribe(java.lang.Runnable)), [unsubscribe](Point#unsubscribe(java.lang.Runnable))`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    
    ### Methods inherited from interface i4Utils.IDestructor
    
    `link, unlink`
    

*   Field Details
    -------------
    
    *   ### ZERO
        
        public static final [PointAttach](PointAttach) ZERO
        
    *   ### value
        
        public final float value
        
    
*   Constructor Details
    -------------------
    
    *   ### PointAttach
        
        public PointAttach(float value, [Point](Point) point)
        
    
*   Method Details
    --------------
    
    *   ### getPoint
        
        public [Point](Point) getPoint()
        
    *   ### setPoint
        
        public void setPoint([Point](Point) newPoint)
        
    *   ### reset
        
        public void reset()
        
        Overrides:
        
        `[reset](Point#reset())` in class `[Point](Point)`
        
    *   ### calc
        
        protected float calc()
        
        Specified by:
        
        `[calc](Point#calc())` in class `[Point](Point)`
        
    *   ### onConstruct
        
        public void onConstruct()
        
    *   ### onDestruct
        
        public void onDestruct()