Package [i4Utils.logger](package-summary.html)

Class AnsiColoredPrintStreamLogHandler
======================================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

[i4Utils.logger.PrintStreamLogHandler](PrintStreamLogHandler.html "class in i4Utils.logger")

i4Utils.logger.AnsiColoredPrintStreamLogHandler

All Implemented Interfaces:

`[LogHandler](LogHandler.html "interface in i4Utils.logger")`

* * *

public class AnsiColoredPrintStreamLogHandler extends [PrintStreamLogHandler](PrintStreamLogHandler.html "class in i4Utils.logger") implements [LogHandler](LogHandler.html "interface in i4Utils.logger")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[ANSI_BLUE](#ANSI_BLUE)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[ANSI_BRIGHT_BLACK](#ANSI_BRIGHT_BLACK)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[ANSI_RED](#ANSI_RED)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[ANSI_RESET](#ANSI_RESET)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[ANSI_WHITE](#ANSI_WHITE)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang")`
    
    `[ANSI_YELLOW](#ANSI_YELLOW)`
    
    ### Fields inherited from class i4Utils.logger.[PrintStreamLogHandler](PrintStreamLogHandler.html "class in i4Utils.logger")
    
    `[level](PrintStreamLogHandler.html#level), [locker](PrintStreamLogHandler.html#locker), [stream](PrintStreamLogHandler.html#stream)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[AnsiColoredPrintStreamLogHandler](#%3Cinit%3E(java.io.PrintStream,i4Utils.logger.Level,java.lang.Object))([PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html "class or interface in java.io") stream, [Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") locker)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")[] stackTraceElements)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone() "class or interface in java.lang"), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object) "class or interface in java.lang"), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize() "class or interface in java.lang"), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass() "class or interface in java.lang"), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode() "class or interface in java.lang"), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify() "class or interface in java.lang"), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll() "class or interface in java.lang"), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait() "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long) "class or interface in java.lang"), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int) "class or interface in java.lang")`
    

*   Field Details
    -------------
    
    *   ### ANSI\_RESET
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") ANSI\_RESET
        
        See Also:
        
        *   [Constant Field Values](../../constant-values.html#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_RESET)
        
    *   ### ANSI\_RED
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") ANSI\_RED
        
        See Also:
        
        *   [Constant Field Values](../../constant-values.html#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_RED)
        
    *   ### ANSI\_YELLOW
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") ANSI\_YELLOW
        
        See Also:
        
        *   [Constant Field Values](../../constant-values.html#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_YELLOW)
        
    *   ### ANSI\_BLUE
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") ANSI\_BLUE
        
        See Also:
        
        *   [Constant Field Values](../../constant-values.html#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_BLUE)
        
    *   ### ANSI\_WHITE
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") ANSI\_WHITE
        
        See Also:
        
        *   [Constant Field Values](../../constant-values.html#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_WHITE)
        
    *   ### ANSI\_BRIGHT\_BLACK
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") ANSI\_BRIGHT\_BLACK
        
        See Also:
        
        *   [Constant Field Values](../../constant-values.html#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_BRIGHT_BLACK)
        
    
*   Constructor Details
    -------------------
    
    *   ### AnsiColoredPrintStreamLogHandler
        
        public AnsiColoredPrintStreamLogHandler([PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html "class or interface in java.io") stream, [Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") locker)
        
    
*   Method Details
    --------------
    
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)
        
        Specified by:
        
        `[log](LogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in interface `[LogHandler](LogHandler.html "interface in i4Utils.logger")`
        
        Overrides:
        
        `[log](PrintStreamLogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in class `[PrintStreamLogHandler](PrintStreamLogHandler.html "class in i4Utils.logger")`
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")\[\] stackTraceElements)
        
        Specified by:
        
        `[log](LogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in interface `[LogHandler](LogHandler.html "interface in i4Utils.logger")`
        
        Overrides:
        
        `[log](PrintStreamLogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in class `[PrintStreamLogHandler](PrintStreamLogHandler.html "class in i4Utils.logger")`