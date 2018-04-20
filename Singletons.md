## Синглтоны

С вложенным классом:
```java
public final class Foo implements Serializable {

    private static final long serialVersionUID = 1L;

    // Wrapped in a inner static class so that loaded only when required
    private static class FooLoader {

        // And no more fear of threads
        private static final Foo INSTANCE = new Foo();
    }

    // TODO add private shouting construcor

    public static Foo getInstance() {
        return FooLoader.INSTANCE;
    }

    // Damn you serialization
    @SuppressWarnings("unused")
    private Foo readResolve() {
        return FooLoader.INSTANCE;
    }
}
```

Enum:
```java
public enum Foo {
       INSTANCE;
   }
```

Which internally will be treated like

```java
public class Foo {

    // It will be our sole hero
    private static final Foo INSTANCE = new Foo();
}
```