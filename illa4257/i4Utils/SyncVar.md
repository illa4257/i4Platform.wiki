package illa4257.i4Utils
# Class `SyncVar`

## Properties
- ### final [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html) `locker`
## Constructors
- ### SyncVar()
- ### SyncVar(T value)
## Methods
- ### void set(T value)
- ### boolean setIfNull(T newValue)
- ### boolean setIfEquals(T newValue, T oldValue)
- ### boolean setIfNotEquals(T newValue)
- ### T computeIfAbsentP(Provider<T> provider)
- ### T getAndSet(T value)
- ### T get()
- ### T get(T alt)


@param alt Alternative object

@return Returns value. If the value is null, it will return alt



- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) toString()
