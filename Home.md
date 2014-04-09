Gravia is the Fuse Portable Runtime. Traditionally tied to OSGi, Gravia is designed to make the Fuse Integration Platform available on a set of supported target containers. This is achieved by decoupling from OSGi while maintaining the notion of modularity and dynamic services.

Supported Target Containers
---------------------------

Initially, the set of supported target containers include

* [Apache Karaf](http://karaf.apache.org/)
* [Apache Tomcat](http://tomcat.apache.org/)
* [JBoss WildFly](http://www.wildfly.org/)

Goals
-----

* Provide a Dynamic Services API as the basis of component integration
* Provide [Declarative Services](http://felix.apache.org/documentation/subprojects/apache-felix-service-component-runtime.html), [Configuration Admin](http://felix.apache.org/documentation/subprojects/apache-felix-config-admin.html) and [HttpService](http://felix.apache.org/documentation/subprojects/apache-felix-http-service.html) functionality
* Provide a modularity layer that works with the modularity concepts provided by the target container
* Provide an abstraction for Resources with associated Capabilities and Requirements
* Provide an Resolver that can find a consistent solution given a set of Capabilities and Requirements
* Provide a Repository of Resource artefacts as well as abstract Feature Resources
* Provide a Provisioner that can provision the Runtime using the Repository and Resolver
* Provide a deployment model that works across all supported target containers

Runtime Design
--------------

The Gravia Runtime comes in two flavours

* [Embedded Runtime](../wiki/Runtime-Design#embedded-runtime)
* [OSGi Runtime](../wiki/Runtime-Design#osgi-runtime)

The Embedded Runtime is used with target containers that do not natively support OSGi (e.g. Tomcat, Wildfly). The OSGi Runtime is used on OSGi containers (e.g. Karaf)

Links
-----

* [Gravia API](http://tdiesler.github.io/gravia/1.1/apidocs)
* [[Tomcat Integration]], [[Provisioning|Tomcat Provisioning]]  
* [[OSGi Integration]], [[Provisioning|OSGi Provisioning]] 
* [[WildFly Integration]], [[Provisioning|WildFly Provisioning]] 