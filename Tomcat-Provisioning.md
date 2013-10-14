![tomcat-modularity](./images/tomcat-modularity.png)

* Common ‘lib’ folder contains jars visible to Tomcat itself and all WARs
* Libs form a flat class path. Split packages cannot be supported
* Common libs cannot be updated without Tomcat restart
* No dependencies between WARs
* All API that can be used/shared across WARs must go to lib
* Implementation can be deployed as WAR
