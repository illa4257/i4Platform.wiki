package illa4257.i4Utils
# Class `JavaInfo`

## Sub classes
- ### [Distribution](JavaInfo\$Distribution)
## Constants
- ### [JavaInfo](JavaInfo) `CURRENT`
## Properties
- ### final int `majorVersion`
- ### final [Arch](Arch) `arch`
- ### final [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) `pathSeparator`
- ### final File `path`
- ### final [Distribution](JavaInfo\$Distribution) `distribution`
## Constructors
- ### JavaInfo(int majorVersion, [Arch](Arch) arch, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) pathSeparator, File path, [Distribution](JavaInfo\$Distribution) distribution)
## Static Methods
- ### [Distribution](JavaInfo\$Distribution) getDistribution([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) vendor, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) vendorVersion, [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) runtimeName, [Arch](Arch) arch)
- ### int getMajor([String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) version)
- ### [JavaInfo](JavaInfo) check(File java)
