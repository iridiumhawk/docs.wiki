```
# log config
#logging.level.* = DEBUG
#logging.pattern.level = %5p %27X{reqId}
logging.level.root=INFO
logging.level.org.springframework.*=DEBUG
logging.level.org.hibernate=DEBUG
#---------------------------------------------------------

#actuator
#port used to expose actuator
management.port=9081

#CIDR allowed to hit actuator
management.address=127.0.0.1

#Whether security should be enabled or disabled altogether
management.security.enabled=true
management.security.roles=ACTUATOR,SUPERUSER

#default user
security.user.role=ACTUATOR
security.user.name=admin
security.user.password=password

spring.jpa.properties.hibernate.hbm2ddl.auto=update
spring.jpa.show-sql = true
```