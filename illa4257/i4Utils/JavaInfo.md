package illa4257.i4Utils
# Class `JavaInfo`

## Sub classes
- ### [Distribution](JavaInfo\$Distribution.md)
## Properties
- ### final int `majorVersion`
- ### final [Arch](Arch.md) `arch`
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `pathSeparator`
- ### final File `path`
- ### final [Distribution](JavaInfo\$Distribution.md) `distribution`
## Constructors
- ### JavaInfo(int majorVersion, [Arch](Arch.md) arch, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) pathSeparator, File path, [Distribution](JavaInfo\$Distribution.md) distribution)
## Static Methods
- ### [Distribution](JavaInfo\$Distribution.md) getDistribution([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) vendor, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) vendorVersion, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) runtimeName)
- ### [JavaInfo](JavaInfo.md) check(File java)
