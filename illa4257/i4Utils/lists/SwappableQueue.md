package illa4257.i4Utils.lists
# Class `SwappableQueue`



A thread-safe class that dynamically switches between two queues on each iterator call.



@param <T> the type of elements held in this queue



## Constructors
- ### SwappableQueue()
- ### SwappableQueue(Collection<T> collection)
## Methods
- ### boolean isEmpty()
- ### int size()
- ### boolean add(T e)
- ### boolean remove(T e)
- ### ConcurrentLinkedQueue get()
- ### ConcurrentLinkedQueue swap()
- ### Iterator iterator()
