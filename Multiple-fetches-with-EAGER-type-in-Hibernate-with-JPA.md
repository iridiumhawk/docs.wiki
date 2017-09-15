### Ошибка: MultipleBagFetchException: cannot simultaneously fetch multiple bags

### Решение:

- Load each collection separately using subselect @Fetch(FetchMode.SELECT)
```java
@OneToMany(mappedBy="parent", fetch=FetchType.EAGER)
@Fetch(value = FetchMode.SUBSELECT)
private List<Child> childs;
```

- @LazyCollection(LazyCollectionOption.FALSE)

- Use unordered collection like Set.

But note that in most cases a Set<Child> is more appropriate than List<Child>, so unless you really need a List - go for Set
