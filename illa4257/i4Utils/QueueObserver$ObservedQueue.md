package illa4257.i4Utils
# Class `ObservedQueue`

## Properties
- ### final ConcurrentLinkedQueue `queue`
- ### final ConcurrentLinkedQueue `newObservers`
- ### final ConcurrentLinkedQueue `observers`
- ### final ConcurrentLinkedQueue `actions`
- ### final ConcurrentLinkedQueue `triggers`
## Methods
- ### void tick()
- ### void addObserver(QueueObserver<T> observer)
- ### void removeObserver(QueueObserver<T> observer)
- ### void add(T element)
- ### void remove(T element)
