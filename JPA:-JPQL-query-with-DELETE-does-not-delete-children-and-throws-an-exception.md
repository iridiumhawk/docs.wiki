DELETE (and INSERT) do not cascade via relationships in JPQL query. This is clearly spelled in specification:

`A delete operation only applies to entities of the specified class and its subclasses. It does not cascade to related entities.`

Only:
```java
EntityManager.remove()
```

https://stackoverflow.com/questions/7825484/jpa-delete-where-does-not-delete-children-and-throws-an-exception