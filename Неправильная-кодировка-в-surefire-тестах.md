При тестировании через surefire:test выводится на консоль: 

`id=1, UID=flk-df-rtt-5645d-ere, name=��������� ������, description=����������� �����������, dateFrom=2015-05-30T10:00, dateUpto=2015-05-30T20:00, locationGps=123 123, country=������, city=���������, street=null, building=null, cabinet=null, level=5`

Помогает добавление в POM плагина (можно даже без -Dfile.encoding=UTF-8):

```xml
<plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.19.1</version>
                <configuration>
                    <argLine>-Dfile.encoding=UTF-8</argLine>
                </configuration>
</plugin>
```