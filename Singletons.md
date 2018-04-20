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
Deserialization destroys the singleton pattern, to overcome this scenario all we need to do it provide the implementation of readResolve() method.
After this you will notice that hashCode of both the instances are same in test program.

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