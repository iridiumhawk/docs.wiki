## Читать файлы из classpath
1. **this.getClass().getResource(resourceName)**: It tries to find the resource in the same package as 'this' class unless we use absolute path starting with '/'

2. **Thread.currentThread().getContextClassLoader().getResource(resourceName)**: A ClassLoader can be passed (shared) when creating a new thread using Thread.setContextClassLoader, so that different thread contexts can load each other classes/resources. If not set, the default is the ClassLoader context of the parent Thread. This method is not appropriate if we want to load resources inside the packages unless we use complete paths starting from root.

3. **ClassLoader.getSystemClassLoader().getResource(resourceName)**: ClassLoader.getSystemClassLoader() gives the class loader used to start the application. we have to use complete path for the resources starting from root.	  

```java
private void loadResource (String resource) throws IOException {
URL u = this.getClass().getResource(resource);
loadResourceByUrl(u, resource);
    }

private void loadResourceWithContextLoader (String resource) throws IOException {
URL u = Thread.currentThread().getContextClassLoader().getResource(resource);
loadResourceByUrl(u, resource);
    }

private void loadResourceWithSystemClassLoader (String resource) throws IOException {
 URL u = ClassLoader.getSystemClassLoader().getResource(resource);
loadResourceByUrl(u, resource);
    }
```