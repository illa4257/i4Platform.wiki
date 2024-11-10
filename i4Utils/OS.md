Package [i4Utils](package-summary)

Class OS
========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.OS

* * *

public class OS extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Nested Class Summary
    --------------------
    
    Nested Classes
    
    Modifier and Type
    
    Class
    
    Description
    
    `static enum`
    
    `[OS.Theme](OS.Theme)`
    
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
    
    `[addThemeListener](#addThemeListener(i4Utils.Runnable1a))([Runnable1a](Runnable1a)<[OS.Theme](OS.Theme)> listener)`
    
    Deprecated.
    
    `static void`
    
    `[fireThemeChanged](#fireThemeChanged(i4Utils.OS.Theme))([OS.Theme](OS.Theme) theme)`
    
    Deprecated.
    
    `static [OS.Theme](OS.Theme)`
    
    `[getCurrentTheme](#getCurrentTheme())()`
    
    Deprecated.
    
    `static void`
    
    `[removeAllThemeListeners](#removeAllThemeListeners())()`
    
    Deprecated.
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Constructor Details
    -------------------
    
    *   ### OS
        
        public OS()
        
    
*   Method Details
    --------------
    
    *   ### fireThemeChanged
        
        public static void fireThemeChanged([OS.Theme](OS.Theme) theme)
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](package-summary) to `i4Framework`.
        
    *   ### getCurrentTheme
        
        public static [OS.Theme](OS.Theme) getCurrentTheme()
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](package-summary) to `i4Framework`.
        
    *   ### addThemeListener
        
        public static void addThemeListener([Runnable1a](Runnable1a)<[OS.Theme](OS.Theme)\> listener)
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](package-summary) to `i4Framework`.
        
    *   ### removeAllThemeListeners
        
        public static void removeAllThemeListeners()
        
        Deprecated.
        
        I'll move [`i4Utils.themeDetectors`](package-summary) to `i4Framework`.