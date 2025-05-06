package illa4257.i4Utils.logger
# Class `i4Logger`

## Example

Usage:
```java
import illa4257.i4Utils.logger.AnsiColoredPrintStreamLogHandler;
import illa4257.i4Utils.logger.i4Logger;

import static illa4257.i4Utils.logger.Level.*;

public class Main {
    public static final i4Logger logger = new i4Logger("MyApp");

    public static void main(final String[] args) {
        logger.registerHandler(new AnsiColoredPrintStreamLogHandler(System.out));
        
        i4Logger.INSTANCE.unregisterAllHandlers().registerHandler(logger);
        System.setOut(logger.newPrintStream(INFO));
        System.setErr(logger.newPrintStream(ERROR));
        Thread.setDefaultUncaughtExceptionHandler((t, e) -> logger.log(e));

        logger.log(INFO, "Hello, world!");
    }
}
```

## Constants
- ### [i4Logger](i4Logger) `INSTANCE`
## Properties
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `name`
## Constructors
- ### i4Logger()
- ### i4Logger([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) name)
## Methods
- ### OutputStream newOutputStream([Level](Level) level)
- ### PrintStream newPrintStream([Level](Level) level)
- ### [i4Logger](i4Logger) registerHandler([ILogHandler](ILogHandler) handler)
- ### [i4Logger](i4Logger) unregisterHandler([ILogHandler](ILogHandler) handler)
- ### [i4Logger](i4Logger) unregisterAllHandlers()
- ### [i4Logger](i4Logger) sub([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) name)
- ### void log([Level](Level) level, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) prefix, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) message)
- ### void log([Level](Level) level, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) prefix, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) message, StackTraceElement[] stackTraceElements)
- ### void log([Level](Level) level, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) message)
- ### void log([Level](Level) level, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) message, StackTraceElement[] stackTraceElements)
- ### void log([Level](Level) level, [Throwable](https://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html) throwable)
- ### void log([Throwable](https://docs.oracle.com/javase/8/docs/api/java/lang/Throwable.html) throwable)
- ### void log([Level](Level) level, Object... objects)
- ### void log([Level](Level) level, [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html) object)
