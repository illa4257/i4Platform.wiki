Package [i4Utils.logger](package-summary)

Class ErrorCollector
====================

[java.lang.Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)

i4Utils.logger.ErrorCollector

All Implemented Interfaces:

`[LogHandler](LogHandler)`

* * *

public class ErrorCollector extends [Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html) implements [LogHandler](LogHandler)

*   Constructor Summary
    -------------------
    
    Constructors
    
    Constructor
    
    Description
    
    `[ErrorCollector](#%3Cinit%3E())()`
    
*   Method Summary
    --------------
    
    All MethodsInstance MethodsConcrete Methods
    
    Modifier and Type
    
    Method
    
    Description
    
    `void`
    
    `[clear](#clear())()`
    
    `[String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)[]`
    
    `[getErrors](#getErrors())()`
    
    `boolean`
    
    `[isEmpty](#isEmpty())()`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)`
    
    `void`
    
    `[log](#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)[] stackTraceElements)`
    
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html)
    
    `[clone](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#clone()), [equals](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object)), [finalize](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#finalize()), [getClass](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#getClass()), [hashCode](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#hashCode()), [notify](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notify()), [notifyAll](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#notifyAll()), [toString](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#toString()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait()), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long)), [wait](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html#wait(long,int))`
    

*   Constructor Details
    -------------------
    
    *   ### ErrorCollector
        
        public ErrorCollector()
        
    
*   Method Details
    --------------
    
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message)
        
        Specified by:
        
        `[log](LogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String))` in interface `[LogHandler](LogHandler)`
        
    *   ### log
        
        public void log([Level](Level) level, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) prefix, [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html) message, [StackTraceElement](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StackTraceElement.html)\[\] stackTraceElements)
        
        Specified by:
        
        `[log](LogHandler#log(i4Utils.logger.Level,java.lang.String,java.lang.String,java.lang.StackTraceElement%5B%5D))` in interface `[LogHandler](LogHandler)`
        
    *   ### isEmpty
        
        public boolean isEmpty()
        
    *   ### getErrors
        
        public [String](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html)\[\] getErrors()
        
    *   ### clear
        
        public void clear()