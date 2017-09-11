### Используем keytool для создания хранилища сертификатов:

c:\Program Files\Java\jdk1.8.0_111\bin\keytool.exe
```
keytool -import -alias www-server -file certfrombrowser.crt -keystore ssl_keystore
Enter keystore password: ***
Trust this certificate? [no]: yes
```

### Предварительно нужно экспортировать сертификат из браузера (Explorer) и сохранить в формате X.509 Base 64.

#### Параметры java для использования SSL:
```
ssl.keyStoreType=pkcs12
ssl.trustStoreType=jks
ssl.keyStore=clientcertificate.p12
ssl.trustStore=ssl_keystore
ssl.keyStorePassword=***
ssl.trustStorePassword=***
net.debug=ssl
```

### Подробнее
<https://docs.oracle.com/javase/6/docs/technotes/tools/windows/keytool.html>