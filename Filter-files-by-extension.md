## Отфильтровать файлы по расширению
```java
final String extension = ".java";
final File currentDir = new File(YOUR_DIRECTORY_PATH);
File[] files = currentDir.listFiles((File pathname) -> pathname.getName().endsWith(extension));
```

Из classpath:
```java
URL url = ClassLoader.getSystemClassLoader().getResource(rootFolder);
URI newUri = new URI(url.toString() + "/" + folderName);
File[] files = new File(newUri).listFiles((File pathname) -> pathname.getName().endsWith(extension));
```