Package [i4Utils](package-summary.html)

Class OS
========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Utils.OS

* * *

public class OS extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static enum`
    
    `[OS.Theme](OS.Theme.html "enum class in i4Utils")`
    
    Deprecated.
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[OS](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsConcrete MethodsDeprecated Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static void`
    
    `[addThemeListener](#addThemeListener(i4Utils.Runnable1a))([Runnable1a](Runnable1a.html "interface in i4Utils")<[OS.Theme](OS.Theme.html "enum class in i4Utils")> listener)`
    
    Deprecated.
    
    `static void`
    
    `[fireThemeChanged](#fireThemeChanged(i4Utils.OS.Theme))([OS.Theme](OS.Theme.html "enum class in i4Utils") theme)`
    
    Deprecated.
    
    `static [OS.Theme](OS.Theme.html "enum class in i4Utils")`
    
    `[getCurrentTheme](#getCurrentTheme())()`
    
    Deprecated.
    
    `static void`
    
    `[removeAllThemeListeners](#removeAllThemeListeners())()`
    
    Deprecated.
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Constructor Details
    -------------------
    
    *   ### OS
        
        public OS()
        
    
*   Method Details
    --------------
    
    *   ### fireThemeChanged
        
        public static void fireThemeChanged([OS.Theme](OS.Theme.html "enum class in i4Utils") theme)
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](themeDetectors/package-summary.html) to `i4Framework`.
        
    *   ### getCurrentTheme
        
        public static [OS.Theme](OS.Theme.html "enum class in i4Utils") getCurrentTheme()
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](themeDetectors/package-summary.html) to `i4Framework`.
        
    *   ### addThemeListener
        
        public static void addThemeListener([Runnable1a](Runnable1a.html "interface in i4Utils")<[OS.Theme](OS.Theme.html "enum class in i4Utils")\> listener)
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](themeDetectors/package-summary.html) to `i4Framework`.
        
    *   ### removeAllThemeListeners
        
        public static void removeAllThemeListeners()
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](themeDetectors/package-summary.html) to `i4Framework`.