### Проверить наличие BOM в начале файла и поставить кодировку, ему соответствующую, в противном случае поставить указанную кодировку.

```java
import org.apache.commons.io.ByteOrderMark;
import org.apache.commons.io.FilenameUtils;
import org.apache.commons.io.IOUtils;
import org.apache.commons.io.input.BOMInputStream;

public static String readResource(String fileName, final Charset encoding) {
    String result;

    log.debug("Reading file: " + fileName);

    try (InputStream is = new FileInputStream(fileName); 
        BOMInputStream bomIS = new BOMInputStream(is,
            ByteOrderMark.UTF_8,
            ByteOrderMark.UTF_16LE,
            ByteOrderMark.UTF_16BE,
            ByteOrderMark.UTF_32LE,
            ByteOrderMark.UTF_32BE)) {

      if (is.available() == 0) {
        throw new RuntimeException("Error open file: " + fileName);
      }

      Charset enc;
      if (bomIS.hasBOM()) {
        enc = Charset.forName(bomIS.getBOMCharsetName());
        log.debug("Set encoding according to the BOM: {}", enc);
      } else {  // No BOM found
        enc = encoding;
        log.debug("Set default encoding: {}", enc);
      }
      result = inputStreamToString(bomIS, enc);

    } catch (IOException ex) {
      throw new RuntimeException("Error read file with given encoding: " + fileName, ex);
    }
    return result;
  }
```
```java
  public static String inputStreamToString(final InputStream is, Charset enc) throws IOException {
    try(StringWriter writer = new StringWriter()) {
      IOUtils.copy(is, writer, enc.name());
      return writer.toString();
    }
  }
```
