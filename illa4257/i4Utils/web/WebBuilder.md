package illa4257.i4Utils.web
# Class `WebBuilder`

## Constants
- ### List `PROTOCOLS`
## Properties
- ### final [SyncVar](SyncVar) `sslSocketFactory`
- ### final AtomicInteger `connectionTimeout`
- ### final AtomicInteger `timeout`
- ### final AtomicInteger `maxRedirects`
- ### final AtomicBoolean `followRedirects`
- ### final AtomicBoolean `sendBaseHeaders`
- ### final ConcurrentHashMap `headers`
## Constructors
- ### WebBuilder()
## Methods
- ### [WebSocket](WebSocket) open([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) uri)
- ### [WebSocket](WebSocket) open([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI) uri)
- ### [WebSocket](WebSocket) open([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI) uri, int maxRedirects)
- ### [WebSocket](WebSocket) send([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI) uri, byte[] data)
- ### [WebSocket](WebSocket) send([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) method, [i4URI](i4URI) uri, byte[] data, int maxRedirects)
- ### InputStream openResource([i4URI](i4URI) uri)
- ### void addTo([ResourceManager](ResourceManager) mgr)
