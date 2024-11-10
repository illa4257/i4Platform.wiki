Package [i4Framework.base](package-summary.html)

Class Framework
===============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Framework.base.Framework

* * *

public abstract class Framework extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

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
    
    `[isThread](#isThread(i4Framework.base.components.Component))([Component](components/Component.html "class in i4Framework.base.components") component)`
    
    `abstract boolean`
    
    `[isUIThread](#isUIThread(i4Framework.base.components.Component))([Component](components/Component.html "class in i4Framework.base.components") component)`
    
    `abstract [FrameworkWindow](FrameworkWindow.html "interface in i4Framework.base")`
    
    `[newWindow](#newWindow(i4Framework.base.components.Window))([Window](components/Window.html "class in i4Framework.base.components") window)`
    
    `static void`
    
    `[registerFramework](#registerFramework(i4Framework.base.Framework))([Framework](Framework.html "class in i4Framework.base") framework)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Constructor Details
    -------------------
    
    *   ### Framework
        
        public Framework()
        
    
*   Method Details
    --------------
    
    *   ### registerFramework
        
        public static void registerFramework([Framework](Framework.html "class in i4Framework.base") framework)
        
    *   ### isThread
        
        public static boolean isThread([Component](components/Component.html "class in i4Framework.base.components") component)
        
    *   ### isUIThread
        
        public abstract boolean isUIThread([Component](components/Component.html "class in i4Framework.base.components") component)
        
    *   ### newWindow
        
        public abstract [FrameworkWindow](FrameworkWindow.html "interface in i4Framework.base") newWindow([Window](components/Window.html "class in i4Framework.base.components") window)