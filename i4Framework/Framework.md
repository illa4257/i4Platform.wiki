Package [i4Framework.base](package-summary)

Class Framework
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Framework.base.Framework

* * *

public abstract class Framework extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Framework](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsInstance MethodsAbstract MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static boolean`
    
    `[isThread](#isThread(i4Framework.base.components.Component))([Component](Component) component)`
    
    `abstract boolean`
    
    `[isUIThread](#isUIThread(i4Framework.base.components.Component))([Component](Component) component)`
    
    `abstract [FrameworkWindow](FrameworkWindow)`
    
    `[newWindow](#newWindow(i4Framework.base.components.Window))([Window](Window) window)`
    
    `static void`
    
    `[registerFramework](#registerFramework(i4Framework.base.Framework))([Framework](Framework) framework)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Constructor Details
    -------------------
    
    *   ### Framework
        
        public Framework()
        
    
*   Method Details
    --------------
    
    *   ### registerFramework
        
        public static void registerFramework([Framework](Framework) framework)
        
    *   ### isThread
        
        public static boolean isThread([Component](Component) component)
        
    *   ### isUIThread
        
        public abstract boolean isUIThread([Component](Component) component)
        
    *   ### newWindow
        
        public abstract [FrameworkWindow](FrameworkWindow) newWindow([Window](Window) window)