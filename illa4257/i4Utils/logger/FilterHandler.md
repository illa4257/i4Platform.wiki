package illa4257.i4Utils.logger
# Class `FilterHandler`

## Properties
- ### final [ILogHandler](ILogHandler) `logHandler`
- ### boolean `isBlockList`
- ### final ConcurrentLinkedQueue `list`
## Constructors
- ### FilterHandler([ILogHandler](ILogHandler) logHandler, boolean isBlockList, Level... levels)
- ### FilterHandler([ILogHandler](ILogHandler) logHandler, boolean isBlockList, Collection<Level> levels)
## Methods
- ### void log([Level](Level) level, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) prefix, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) message)
- ### void log([Level](Level) level, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) prefix, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) message, StackTraceElement[] stackTraceElements)
