Получаем hash **всего** объекта в виде строки:

```java 
try (ByteArrayOutputStream baos = new ByteArrayOutputStream(); ObjectOutputStream oos = new ObjectOutputStream(
        baos)) {
      oos.writeObject(object);
      MessageDigest md = MessageDigest.getInstance("SHA1");
      byte[] digest = md.digest(baos.toByteArray());
      return DatatypeConverter.printHexBinary(digest);
    } catch (IOException | NoSuchAlgorithmException e) {
      log.error("Exception while hash counting, {}", e.getMessage());
      return "";
    }
````

Hash для объекта только по **определенным** полям:

**pom.xml**

```
    <dependency>
      <groupId>com.google.guava</groupId>
      <artifactId>guava</artifactId>
      <version>24.0-jre</version>
    </dependency>
```

```java
import com.google.common.hash

public String getChecksum(Entity object) {

    Funnel<Entity> funnel = (Funnel<Entity>) (entity, into) -> into
        .putString(revertNullIntoString(entity.getEntityAliasName()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getDocId()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getDocIdXPath()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getRequestBody()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getRequestHeaders()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getSenderQueueName()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getReceiverQueueName()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getHost()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getPort()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getHttpMethod()), Charsets.UTF_8)
        .putString(revertNullIntoString(entity.getInputURL()), Charsets.UTF_8);

    HashFunction hf = Hashing.sha256();
    HashCode hc = hf.newHasher()
        .putObject(object, funnel)
        .hash();

    return DatatypeConverter.printHexBinary(hc.asBytes());
```
