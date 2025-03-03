package illa4257.i4Utils.web
# Class `WebSocket`

## Properties
- ### final boolean `isServer`
- ### int `responseCode`
- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `path`
- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `protocol`
- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `method`
- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `responseStatus`
- ### final Map `headers`
## Constructors
- ### WebSocket(Socket socket, boolean isServer)
- ### WebSocket([WebStream](WebStream.md) stream, boolean isServer)
## Methods
- ### void readData()
- ### [WebInputStream](WebInputStream.md) getInputStream()
