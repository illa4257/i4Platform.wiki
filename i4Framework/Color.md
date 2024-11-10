Package [i4Framework.base](package-summary)

Class Color
===========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Framework.base.Color

* * *

public class Color extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final float`
    
    `[alpha](#alpha)`
    
    `static final [Color](Color)`
    
    `[BLACK](#BLACK)`
    
    `final float`
    
    `[blue](#blue)`
    
    `final float`
    
    `[green](#green)`
    
    `final float`
    
    `[red](#red)`
    
    `static final [Color](Color)`
    
    `[WHITE](#WHITE)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[Color](#%3Cinit%3E(float,float,float))(float red, float green, float blue)`
    
    `[Color](#%3Cinit%3E(float,float,float,float))(float red, float green, float blue, float alpha)`
    
    `[Color](#%3Cinit%3E(int,int,int))(int red, int green, int blue)`
    
    `[Color](#%3Cinit%3E(int,int,int,int))(int red, int green, int blue, int alpha)`
    
    `[Color](#%3Cinit%3E(java.awt.Color))([Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html) color)`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static [Color](Color)`
    
    `[repeat3](#repeat3(float))(float value)`
    
    `static [Color](Color)`
    
    `[repeat3](#repeat3(int))(int value)`
    
    `[Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html)`
    
    `[toAwtColor](#toAwtColor())()`
    
    `[Color](Color)`
    
    `[withAlpha](#withAlpha(float))(float newAlpha)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### WHITE
        
        public static final [Color](Color) WHITE
        
    *   ### BLACK
        
        public static final [Color](Color) BLACK
        
    *   ### red
        
        public final float red
        
    *   ### green
        
        public final float green
        
    *   ### blue
        
        public final float blue
        
    *   ### alpha
        
        public final float alpha
        
    
*   Constructor Details
    -------------------
    
    *   ### Color
        
        public Color(float red, float green, float blue)
        
    *   ### Color
        
        public Color(float red, float green, float blue, float alpha)
        
    *   ### Color
        
        public Color(int red, int green, int blue)
        
    *   ### Color
        
        public Color(int red, int green, int blue, int alpha)
        
    *   ### Color
        
        public Color([Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html) color)
        
    
*   Method Details
    --------------
    
    *   ### repeat3
        
        public static [Color](Color) repeat3(float value)
        
    *   ### repeat3
        
        public static [Color](Color) repeat3(int value)
        
    *   ### withAlpha
        
        public [Color](Color) withAlpha(float newAlpha)
        
    *   ### toAwtColor
        
        public [Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html) toAwtColor()