package illa4257.i4Utils.lists
# Class `MutableCharArray`

## Properties
- ### final int `pageSize`
## Constructors
- ### MutableCharArray()
- ### MutableCharArray(int pageSize)
## Methods
- ### boolean isEmpty()
- ### int size()
- ### void clear()
- ### boolean removeB(int index)
- ### void remove(int index)
- ### void removeRange(int from, int to)
- ### void add(char ch)
- ### void add(char ch, int index)
- ### void add(char[] charArray)
- ### void addDirect(char[] charArray)
- ### void add(char[] charArray, int offset, int length)
- ### void addDirect(char[] charArray, int offset, int length)
- ### void add(char[] charArray, int index)
- ### void addDirect(char[] charArray, int index)
- ### void add(char[] charArray, int index, int offset, int length)
- ### void addDirect(char[] charArray, int index, int offset, int length)
- ### [Character](https://docs.oracle.com/javase/8/docs/api/java/lang/Character.html) getChar(int i, [Character](https://docs.oracle.com/javase/8/docs/api/java/lang/Character.html) defaultValue)
- ### char getChar(int index)


Retrieves a character at a specific index.

@param index index

@return char



- ### char[] getChars()


Returns the text contained in this MutableCharArray.

For stronger security, it is recommended that the returned character array be cleared after use by setting each character to zero.



- ### byte[] getBytes(Charset charset)
- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) getString()


Returns the text contained in this MutableCharArray.

<p>

Note: Not recommended for sensitive information because you can’t clear String.

For sensitive information, use the {@link #getChars()} method.

</p>



@return String



- ### [String](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) toString()
