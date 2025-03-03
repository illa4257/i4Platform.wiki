package illa4257.i4Utils.lists
# Class `FastList`

## Sub classes
- ### [State](FastList\$State.md)
- ### [EmptyState](FastList\$EmptyState.md)
- ### [ArrayState](FastList\$ArrayState.md)
- ### [AddState](FastList\$AddState.md)
- ### [RemoveByIndexState](FastList\$RemoveByIndexState.md)
## Properties
- ### final [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html) `writeLocker`
## Constructors
- ### FastList(Class<E> type)
- ### FastList(E[] array)
## Methods
- ### [State](FastList\$State.md) getState()
- ### void setState(State<E> newState)
- ### void optimize()
- ### boolean isEmpty()
- ### int size()
- ### E get(int index)
- ### Iterator iterator()
- ### void add(int index, E element)
- ### void clear()
- ### [State](FastList\$State.md) getStateAndClear()
- ### E[] toArray()
