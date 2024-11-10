Package [i4Utils.logger](package-summary)

Interface LogHandler
====================

All Known Implementing Classes:

`[AnsiColoredPrintStreamLogHandler](AnsiColoredPrintStreamLogHandler)`, `[ErrorCollector](ErrorCollector)`, `[i4Logger](i4Logger)`, `[PrintStreamLogHandler](PrintStreamLogHandler)`

* * *

public interface LogHandler

*   Method Summary
    --------------
    
    All MethodsInstance MethodsAbstract Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)[] stackTraceElements)`
    

*   Method Details
    --------------
    
    *   ### log
        
        void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)
        
    *   ### log
        
        void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)\[\] stackTraceElements)