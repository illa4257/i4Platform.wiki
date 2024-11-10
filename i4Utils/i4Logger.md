Package [i4Utils.logger](package-summary.html)

Class i4Logger
==============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Utils.logger.i4Logger

All Implemented Interfaces:

`[LogHandler](LogHandler.html "interface in i4Utils.logger")`

* * *

public class i4Logger extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") implements [LogHandler](LogHandler.html "interface in i4Utils.logger")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `static final [i4Logger](i4Logger.html "class in i4Utils.logger")`
    
    `[INSTANCE](#INSTANCE)`
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[name](#name)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[i4Logger](#%3Cinit%3E())()`
    
    `[i4Logger](#%3Cinit%3E(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") name)`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static [i4Logger](i4Logger.html "class in i4Utils.logger")`
    
    `[getParent](#getParent())()`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.Object))([Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") object)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.Object...))([Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")... objects)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")[] stackTraceElements)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")[] stackTraceElements)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.Throwable))([Level](Level.html "enum class in i4Utils.logger") level, [Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html "class or interface in java.lang") throwable)`
    
    `void`
    
    `[log](#log(java.lang.Throwable))([Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html "class or interface in java.lang") throwable)`
    
    `[OutputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html "class or interface in java.io")`
    
    `[newOutputStream](#newOutputStream(i4Utils.logger.Level))([Level](Level.html "enum class in i4Utils.logger") level)`
    
    `boolean`
    
    `[registerHandler](#registerHandler(i4Utils.logger.LogHandler))([LogHandler](LogHandler.html "interface in i4Utils.logger") handler)`
    
    `static boolean`
    
    `[setParent](#setParent(i4Utils.logger.i4Logger))([i4Logger](i4Logger.html "class in i4Utils.logger") newParent)`
    
    `[i4Logger](i4Logger.html "class in i4Utils.logger")`
    
    `[sub](#sub(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") name)`
    
    `boolean`
    
    `[unregisterHandler](#unregisterHandler(i4Utils.logger.LogHandler))([LogHandler](LogHandler.html "interface in i4Utils.logger") handler)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### INSTANCE
        
        public static final [i4Logger](i4Logger.html "class in i4Utils.logger") INSTANCE
        
    *   ### name
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") name
        
    
*   Constructor Details
    -------------------
    
    *   ### i4Logger
        
        public i4Logger()
        
    *   ### i4Logger
        
        public i4Logger([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") name)
        
    
*   Method Details
    --------------
    
    *   ### setParent
        
        public static boolean setParent([i4Logger](i4Logger.html "class in i4Utils.logger") newParent)
        
    *   ### getParent
        
        public static [i4Logger](i4Logger.html "class in i4Utils.logger") getParent()
        
    *   ### newOutputStream
        
        public [OutputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html "class or interface in java.io") newOutputStream([Level](Level.html "enum class in i4Utils.logger") level)
        
    *   ### registerHandler
        
        public boolean registerHandler([LogHandler](LogHandler.html "interface in i4Utils.logger") handler)
        
    *   ### unregisterHandler
        
        public boolean unregisterHandler([LogHandler](LogHandler.html "interface in i4Utils.logger") handler)
        
    *   ### sub
        
        public [i4Logger](i4Logger.html "class in i4Utils.logger") sub([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") name)
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)
        
        Specified by:
        
        `[log](LogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in interface `[LogHandler](LogHandler.html "interface in i4Utils.logger")`
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")\[\] stackTraceElements)
        
        Specified by:
        
        `[log](LogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in interface `[LogHandler](LogHandler.html "interface in i4Utils.logger")`
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")\[\] stackTraceElements)
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html "class or interface in java.lang") throwable)
        
    *   ### log
        
        public void log([Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html "class or interface in java.lang") throwable)
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")... objects)
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") object)

# Example

```java
import i4Utils.logger.AnsiColoredPrintStreamLogHandler;
import i4Utils.logger.Level;
import i4Utils.logger.i4Logger;

import java.io.PrintStream;

public class Main {
    public static final i4Logger logger = new i4Logger("MyApp");

    public static void main(final String... args) {
        i4Logger.setParent(logger);
        logger.registerHandler(new AnsiColoredPrintStreamLogHandler(System.out, Level.INFO, System.out));
        logger.registerHandler(new AnsiColoredPrintStreamLogHandler(System.out, Level.DEBUG, System.out));
        logger.registerHandler(new AnsiColoredPrintStreamLogHandler(System.out, Level.WARN, System.out));
        logger.registerHandler(new AnsiColoredPrintStreamLogHandler(System.out, Level.ERROR, System.out));

        System.setOut(new PrintStream(logger.newOutputStream(Level.INFO)));
        System.setErr(new PrintStream(logger.newOutputStream(Level.ERROR)));
        
        logger.log(Level.INFO, "Hello, world!");
    }
}
```