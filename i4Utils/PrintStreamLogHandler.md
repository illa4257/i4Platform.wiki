Package [i4Utils.logger](package-summary.html)

Class PrintStreamLogHandler
===========================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")

i4Utils.logger.PrintStreamLogHandler

All Implemented Interfaces:

`[LogHandler](LogHandler.html "interface in i4Utils.logger")`

Direct Known Subclasses:

`[AnsiColoredPrintStreamLogHandler](AnsiColoredPrintStreamLogHandler.html "class in i4Utils.logger")`

* * *

public class PrintStreamLogHandler extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") implements [LogHandler](LogHandler.html "interface in i4Utils.logger")

*   Field Summary
    -------------
    
    Fields
    
    Modifier and Type
    
    Field
    
    Description
    
    `final [Level](Level.html "enum class in i4Utils.logger")`
    
    `[level](#level)`
    
    `protected final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang")`
    
    `[locker](#locker)`
    
    `protected final [PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html "class or interface in java.io")`
    
    `[stream](#stream)`
    
*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[PrintStreamLogHandler](#%3Cinit%3E(java.io.PrintStream,i4Utils.logger.Level,java.lang.Object))([PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html "class or interface in java.io") stream, [Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") locker)`
    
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
    
    *   ### locker
        
        protected final [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") locker
        
    *   ### level
        
        public final [Level](Level.html "enum class in i4Utils.logger") level
        
    *   ### stream
        
        protected final [PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html "class or interface in java.io") stream
        
    
*   Constructor Details
    -------------------
    
    *   ### PrintStreamLogHandler
        
        public PrintStreamLogHandler([PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html "class or interface in java.io") stream, [Level](Level.html "enum class in i4Utils.logger") level, [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html "class or interface in java.lang") locker)
        
    
*   Method Details
    --------------
    
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message)
        
        Specified by:
        
        `[log](LogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in interface `[LogHandler](LogHandler.html "interface in i4Utils.logger")`
        
    *   ### log
        
        public void log([Level](Level.html "enum class in i4Utils.logger") level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html "class or interface in java.lang") message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html "class or interface in java.lang")\[\] stackTraceElements)
        
        Specified by:
        
        `[log](LogHandler.html#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in interface `[LogHandler](LogHandler.html "interface in i4Utils.logger")`