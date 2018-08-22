Get URL for file in folder in classpath:

```java
public static String getPathToFile(String folder, String fileName) throws IOException {
    URL url = ClassLoader.getSystemClassLoader().getResource(folder);
    URI newUri = null;
    try {
      newUri = new URI(url.toString());
    } catch (URISyntaxException e) {
      throw new RuntimeException("Cannot find file with test case - " + fileName);
    }
    
    String pathToFile;
    final Optional<Path> first = Files.walk(Paths.get(newUri))
        .filter(path -> !Files.isDirectory(path))
        .filter(path -> path.toString().contains(fileName))
        .findFirst();

    if (first.isPresent()) {
      pathToFile = first.get().toString();
//      log.trace("Path to xml file:\n{}", pathToFile);
    } else {
      throw new RuntimeException("Cannot find file with test case - " + fileName);
    }
    return pathToFile;
  }
```

Read:

```java
FileInputStream inputStream = new FileInputStream(getPathToFile(folder, fileName))
```
