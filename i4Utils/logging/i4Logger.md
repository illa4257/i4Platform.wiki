## i4Logger

### Example

```java
import i4Utils.logger.AnsiColoredPrintStreamLogHandler;
import i4Utils.logger.Level;
import i4Utils.logger.i4Logger;

import java.io.PrintStream;

public class Main {
    public static final i4Logger logger = new i4Logger("i4FileShare");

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