Package [i4Utils.logger](package-summary)

Class AnsiColoredPrintStreamLogHandler
======================================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

[i4Utils.logger.PrintStreamLogHandler](PrintStreamLogHandler)

i4Utils.logger.AnsiColoredPrintStreamLogHandler

All Implemented Interfaces:

`[LogHandler](LogHandler)`

* * *

public class AnsiColoredPrintStreamLogHandler extends [PrintStreamLogHandler](PrintStreamLogHandler) implements [LogHandler](LogHandler)

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[ANSI_BLUE](#ANSI_BLUE)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[ANSI_BRIGHT_BLACK](#ANSI_BRIGHT_BLACK)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[ANSI_RED](#ANSI_RED)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[ANSI_RESET](#ANSI_RESET)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[ANSI_WHITE](#ANSI_WHITE)`
    
    `static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)`
    
    `[ANSI_YELLOW](#ANSI_YELLOW)`
    
    ### Fields inherited from class i4Utils.logger.[PrintStreamLogHandler](PrintStreamLogHandler)
    
    `[level](PrintStreamLogHandler#level), [locker](PrintStreamLogHandler#locker), [stream](PrintStreamLogHandler#stream)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[AnsiColoredPrintStreamLogHandler](#%3Cinit%3E(java.io.PrintStream,i4Utils.logger.Level,java.lang.Object))([PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html) stream, [Level](Level) level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) locker)`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)[] stackTraceElements)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Field Details
    -------------
    
    *   ### ANSI\_RESET
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) ANSI\_RESET
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_RESET)
        
    *   ### ANSI\_RED
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) ANSI\_RED
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_RED)
        
    *   ### ANSI\_YELLOW
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) ANSI\_YELLOW
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_YELLOW)
        
    *   ### ANSI\_BLUE
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) ANSI\_BLUE
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_BLUE)
        
    *   ### ANSI\_WHITE
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) ANSI\_WHITE
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_WHITE)
        
    *   ### ANSI\_BRIGHT\_BLACK
        
        public static final [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) ANSI\_BRIGHT\_BLACK
        
        See Also:
        
        *   [Constant Field Values](constant-values#i4Utils.logger.AnsiColoredPrintStreamLogHandler.ANSI_BRIGHT_BLACK)
        
    
*   Constructor Details
    -------------------
    
    *   ### AnsiColoredPrintStreamLogHandler
        
        public AnsiColoredPrintStreamLogHandler([PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html) stream, [Level](Level) level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) locker)
        
    
*   Method Details
    --------------
    
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)
        
        Specified by:
        
        `[log](LogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in interface `[LogHandler](LogHandler)`
        
        Overrides:
        
        `[log](PrintStreamLogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in class `[PrintStreamLogHandler](PrintStreamLogHandler)`
        
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)\[\] stackTraceElements)
        
        Specified by:
        
        `[log](LogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in interface `[LogHandler](LogHandler)`
        
        Overrides:
        
        `[log](PrintStreamLogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in class `[PrintStreamLogHandler](PrintStreamLogHandler)`