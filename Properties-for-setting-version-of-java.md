В pom нужно явно прописать версию java, иначе в IDEA она будет сбрасываться на 1.5 при компиляции. Параметр maven.compiler.source/maven.compiler.target.

```xml
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <java.version>1.8</java.version>
    <!--Target byte code being changed/reset to 1.5 if did'nt set explicit to 1.8-->
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
  </properties>
```