### The whole file in one line, just java
```java
byte[] fileBytes = Files.readAllBytes(Paths.get(fileAbsolutePath));
        String s = new String(fileBytes, StandardCharsets.UTF_8);
```
### Guava
```java
String text = Resources.toString(Resources.getResource("foo.txt"), Charsets.UTF_8);
```
```java
Files.toString(file, UTF_8)
```

### Commons IO
```java
try(InputStream is = new FileInputStream(fileName)) {
String s = IOUtils.toString(is, StandardCharsets.UTF_8);
}
```

### Strange one
```java
String content = (new BufferedReader(new InputStreamReader(new FileInputStream("myfile")))).lines()
            .collect(() -> new StringBuilder(),
                (b, l) -> b.append(l).append(String.format("%n")),
                (b1, b2) -> b1.append(b2))
            .toString()
```
