This part of the reference documentation covers all the pivotal technologies on which is build the OAP.


## 1. The IoC Container

The chapter covers OAP’s Inversion of Control (IoC) container.

### 1.1 Service declaration
An OAP IoC container manages one or more services. To declare service the oap-module config is used, it can be yaml or conf format.
Let's see how to declare a simple service.

```java
package io.xenoss.examples;

public class DBService {

   private String dbUrl;
   private String username;
   private String password;

   public DBService(String dbUrl, String username, String password) {
       this.dbUrl = dbUrl;
       this.username = username;
       this.password = password;
   }

  ...

}
```
Then we need to create `oap-module` config with definition of the service above.

For oap-module.yaml

```yaml
name: repositories

services:
  dbService:
    implementation: io.xenoss.examples.DBService
    name: db_service
    parameters:
      dbUrl: jdbc:mysql://localhost:3306/testDb 
      username: admin
      password: admin123
```

For oap-module.conf

```conf
name = repositories

services {
  dbService {
    implementation = io.xenoss.examples.DBService
    name = db_service
    parameters {
      dbUrl = jdbc:mysql://localhost:3306/testDb 
      username = admin
      password = admin123
  }
}
```

This instructs the OAP container to create the new service at startup. The above service definition requires you to specify two mandatory attributes `implementation` and `parameters` as we have a non-empty constrictor. The parameters are the named parameters from the constructor and order is not important. The `name` attribute is optional and is used to refer to this service as a dependency in the other services (more details in the next section).



### 1.2 Dependencies and parameters
### 1.3 Service lifecycle
### 1.4 Listeners