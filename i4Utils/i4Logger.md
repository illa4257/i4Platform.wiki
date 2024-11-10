Package [i4Utils.logger](package-summary)

Class i4Logger
==============

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.logger.i4Logger

All Implemented Interfaces:

`[LogHandler](LogHandler)`

* * *

public class i4Logger extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) implements [LogHandler](LogHandler)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `static final [i4Logger](i4Logger)`
    
    `[INSTANCE](#INSTANCE)`
    
    `final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[name](#name)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[i4Logger](#%3Cinit%3E())()`
    
    `[i4Logger](#%3Cinit%3E(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) name)`
    
*   Method Summary
    --------------
    
    All MethodsStatic MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `static [i4Logger](i4Logger)`
    
    `[getParent](#getParent())()`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.Object))([Level](Level) level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) object)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.Object...))([Level](Level) level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)... objects)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)[] stackTraceElements)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)[] stackTraceElements)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.Throwable))([Level](Level) level, [Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html) throwable)`
    
    `void`
    
    `[log](#log(java.lang.Throwable))([Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html) throwable)`
    
    `[OutputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html)`
    
    `[newOutputStream](#newOutputStream(i4Utils.logger.Level))([Level](Level) level)`
    
    `boolean`
    
    `[registerHandler](#registerHandler(i4Utils.logger.LogHandler))([LogHandler](LogHandler) handler)`
    
    `static boolean`
    
    `[setParent](#setParent(i4Utils.logger.i4Logger))([i4Logger](i4Logger) newParent)`
    
    `[i4Logger](i4Logger)`
    
    `[sub](#sub(java.lang.String))([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) name)`
    
    `boolean`
    
    `[unregisterHandler](#unregisterHandler(i4Utils.logger.LogHandler))([LogHandler](LogHandler) handler)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### INSTANCE
        
        public static final [i4Logger](i4Logger) INSTANCE
        
    *   ### name
        
        public final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) name
        
    
*   Constructor Details
    -------------------
    
    *   ### i4Logger
        
        public i4Logger()
        
    *   ### i4Logger
        
        public i4Logger([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) name)
        
    
*   Method Details
    --------------
    
    *   ### setParent
        
        public static boolean setParent([i4Logger](i4Logger) newParent)
        
    *   ### getParent
        
        public static [i4Logger](i4Logger) getParent()
        
    *   ### newOutputStream
        
        public [OutputStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/OutputStream.html) newOutputStream([Level](Level) level)
        
    *   ### registerHandler
        
        public boolean registerHandler([LogHandler](LogHandler) handler)
        
    *   ### unregisterHandler
        
        public boolean unregisterHandler([LogHandler](LogHandler) handler)
        
    *   ### sub
        
        public [i4Logger](i4Logger) sub([String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) name)
        
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)
        
        Specified by:
        
        `[log](LogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in interface `[LogHandler](LogHandler)`
        
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)\[\] stackTraceElements)
        
        Specified by:
        
        `[log](LogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in interface `[LogHandler](LogHandler)`
        
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)
        
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)\[\] stackTraceElements)
        
    *   ### log
        
        public void log([Level](Level) level, [Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html) throwable)
        
    *   ### log
        
        public void log([Throwable](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html) throwable)
        
    *   ### log
        
        public void log([Level](Level) level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)... objects)
        
    *   ### log
        
        public void log([Level](Level) level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) object)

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