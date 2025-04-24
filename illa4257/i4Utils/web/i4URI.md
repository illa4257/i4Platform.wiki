package illa4257.i4Utils.web
# Class `i4URI`

## Properties
- ### final int `port`
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `fullPath`
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `path`
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `scheme`
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `domain`
- ### final char[][] `userInfo`
- ### final Map `queries`


## Constructors
- ### i4URI([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) scheme, char[][] userInfo, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) domain, int port, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) fullPath)
- ### i4URI([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) scheme, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) domain, int port, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) fullPath)
- ### i4URI([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) scheme, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) domain, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) path)
- ### i4URI(URI uri)
- ### i4URI([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) uri, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) defaultScheme)
- ### i4URI([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) uri)
## Static Methods
- ### char[][] parseUserInfo([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) userInfo)
- ### void parseQueries(Map<String,String> map, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) queries)
## Methods
- ### boolean equals([Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html) o)
- ### int hashCode()
- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) toString()
