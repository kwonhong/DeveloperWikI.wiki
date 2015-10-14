## Guava New Collections
### Multiset
- Generalization of the notion of set in which members are allowed to appear more than once.
- The order of elements is irrelevant. In other words, multi-sets {a, a, b} and {a, b, a} are equal.
- This collection is similar to **ArrayList<E> without ordering constraint** and **Map<E, Integer> with elements and counts**.

#### Useful Functions
``` java
count(E) // Count the number of occurrences of an element that have been added to this multiset
elementSet() // View the distinct elements of a Multiset<E> as a Set<E>
entrySet() // Simliar to Map.entrySet(), returns a Set<Multiset.Entry<E>>, containing entries supporting getElement() and getCount()
```