Package [i4Utils.logger](package-summary.html)

Interface LogHandler
====================

All Known Implementing Classes:

`[AnsiColoredPrintStreamLogHandler](AnsiColoredPrintStreamLogHandler.html "class in i4Utils.logger")`, `[ErrorCollector](ErrorCollector.html "class in i4Utils.logger")`, `[i4Logger](i4Logger.html "class in i4Utils.logger")`, `[PrintStreamLogHandler](PrintStreamLogHandler.html "class in i4Utils.logger")`

* * *

public interface LogHandler

*   Method Summary
    --------------
    
    All MethodsInstance MethodsAbstract Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")[] stackTraceElements)`
    

*   Method Details
    --------------
    
    *   ### log
        
        void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)
        
    *   ### log
        
        void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")\[\] stackTraceElements)