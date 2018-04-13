## Прочитать весь файл целиком

```java
      try (Stream<String> lines = Files.readAllLines(Paths.get(), Charset.defaultCharset())) {
        lines.forEach(line -> allLines.add(line));
      }
```