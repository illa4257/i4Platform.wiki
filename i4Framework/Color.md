Package [i4Framework.base](package-summary.html)

Class Color
===========

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Framework.base.Color

* * *

public class Color extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final float`
    
    `[alpha](#alpha)`
    
    `static final [Color](Color.html "class in i4Framework.base")`
    
    `[BLACK](#BLACK)`
    
    `final float`
    
    `[blue](#blue)`
    
    `final float`
    
    `[green](#green)`
    
    `final float`
    
    `[red](#red)`
    
    `static final [Color](Color.html "class in i4Framework.base")`
    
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
    
    `[Color](#%3Cinit%3E(java.awt.Color))([Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html "class or interface in java.awt") color)`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static [Color](Color.html "class in i4Framework.base")`
    
    `[repeat3](#repeat3(float))(float value)`
    
    `static [Color](Color.html "class in i4Framework.base")`
    
    `[repeat3](#repeat3(int))(int value)`
    
    `[Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html "class or interface in java.awt")`
    
    `[toAwtColor](#toAwtColor())()`
    
    `[Color](Color.html "class in i4Framework.base")`
    
    `[withAlpha](#withAlpha(float))(float newAlpha)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### WHITE
        
        public static final [Color](Color.html "class in i4Framework.base") WHITE
        
    *   ### BLACK
        
        public static final [Color](Color.html "class in i4Framework.base") BLACK
        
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
        
        public Color([Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html "class or interface in java.awt") color)
        
    
*   Method Details
    --------------
    
    *   ### repeat3
        
        public static [Color](Color.html "class in i4Framework.base") repeat3(float value)
        
    *   ### repeat3
        
        public static [Color](Color.html "class in i4Framework.base") repeat3(int value)
        
    *   ### withAlpha
        
        public [Color](Color.html "class in i4Framework.base") withAlpha(float newAlpha)
        
    *   ### toAwtColor
        
        public [Color](https://docs.oracle.com/en/java/javase/17/docs/api/java.desktop/java/awt/Color.html "class or interface in java.awt") toAwtColor()