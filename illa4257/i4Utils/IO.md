package illa4257.i4Utils
# Class `IO`

## Constants
- ### int `BUFFER_SIZE`
## Static Methods
- ### byte[] readFully(InputStream inputStream, boolean close)
- ### byte[] readFully(InputStream inputStream)
- ### byte[] readFully(File path)
- ### byte[] toBytes(Charset charset, char[] charArray)
- ### byte readByte(InputStream is)


Tries to read a byte, if it reaches the end, it throws IOException.

@param is InputStream

@return byte

@throws IOException if any input stream throws IOException, or if it reaches the end.



- ### int readByteI(InputStream is)


Tries to read a byte, if it reaches the end, it throws IOException.

@param is InputStream

@return byte

@throws IOException if any input stream throws IOException, or if it reaches the end.



- ### void readByteArray(InputStream stream, byte[] array, int length)


Reads the whole array, if it fails then it throws IOException.

@param stream InputStream

@param array Result

@param length Number of bytes to read

@throws IOException if any input stream throws IOException, or if it reaches the end.



- ### void readByteArray(InputStream stream, byte[] array)


Reads the whole array, if it fails then it throws IOException.

@param stream InputStream

@param array Result

@throws IOException if any input stream throws IOException, or if it reaches the end.



- ### byte[] readByteArray(InputStream stream, int length)


Creates and reads the whole array, if it fails then it throws IOException.

@param stream InputStream

@param length Length of the byte array

@throws IOException if any input stream throws IOException, or if it reaches the end.



- ### int readBEInteger(InputStream stream)


Reads integer in big endian order.



<pre>

{@code (readByte(stream) << 24) + (readByte(stream) << 16) + (readByte(stream) << 8) + readByte(stream) }

</pre>



@param stream InputStream

@return Integer

@throws IOException if any input stream throws IOException, or if it reaches the end.



- ### void writeBEInteger(OutputStream stream, int number)


Writes in big-endian order.



<pre>

{@code

stream.write(number >> 24);

stream.write(number >> 16);

stream.write(number >> 8);

stream.write(number);

}

</pre>



@param stream OutputStream

@param number Integer



