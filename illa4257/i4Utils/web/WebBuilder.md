package illa4257.i4Utils.web
# Class `WebBuilder`

## Constants
- ### List `METHODS`
- ### List `PROTOCOLS`
## Properties
- ### final [SyncVar](SyncVar.md) `sslSocketFactory`
- ### final AtomicInteger `connectionTimeout`
- ### final AtomicInteger `timeout`
- ### final AtomicInteger `maxRedirects`
- ### final AtomicBoolean `followRedirects`
- ### final AtomicBoolean `sendBaseHeaders`
- ### final ConcurrentHashMap `headers`
## Constructors
- ### WebBuilder()
## Methods
- ### [WebSocket](WebSocket.md) open([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) uri)
- ### [WebSocket](WebSocket.md) open([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI.md) uri)
- ### [WebSocket](WebSocket.md) open([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI.md) uri, int maxRedirects)
- ### [WebSocket](WebSocket.md) send([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI.md) uri, byte[] data)
- ### [WebSocket](WebSocket.md) send([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI.md) uri, byte[] data, int maxRedirects)
