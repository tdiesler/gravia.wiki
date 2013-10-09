Gravia is the Fuse Portable Runtime. Traditionally tied to OSGi, Gravia is designed to make the Fuse Integration Platform available on a set of supported target containers. 

### Supported Target Containers

The set of supported target containers includes but is not limited to 

* [OSGi Framework](http://felix.apache.org/documentation/subprojects/apache-felix-framework/apache-felix-framework-usage-documentation.html)
* [Apache Tomcat](http://tomcat.apache.org/)
* [JBoss WildFly](http://www.wildfly.org/)

### Goals

* Provide a Dynamic Services API as the basis of component integration
* Provide [Declarative Services](http://felix.apache.org/documentation/subprojects/apache-felix-service-component-runtime.html) and [Configuration Admin](http://felix.apache.org/documentation/subprojects/apache-felix-config-admin.html) functionality
* Provide a modularity layer that works with the modularity concepts provided by the target container
* Provide an abstraction for Resources with associated Capabilities and Requirements
* Provide an Resolver that can find a consistent solution given a set of Capabilities and Requirements
* Provide a Repository of actual Resource artefacts as well as abstract Feature Resources
* Provide a Provisioner that can provision the Runtime using the Repository and Resolver
* Provide a deployment model that works across all supported target containers

### Design

The Gravia Runtime comes in two flavours

* Embedded Runtime
* OSGi Runtime

The Embedded Runtime is used with target containers that do not natively support OSGi (e.g. Tomcat, Wildfly). The OSGi Runtime is used on OSGi containers (e.g. Apache Felix, Equinox)

#### Embedded Runtime

<table>
<tr><td>
![gravia-embedded-runtime](./wiki/images/gravia-embedded-runtime.png)
</td>
<td>
bla
</td>
</tr>
</table>

The Gravia Runtime supports a Modules and Services API that should look familiar to those who know OSGi. It is however no replacement of an OSGi Framework, instead it provides a subset of OSGi functionality in its own API.

Using the Gravia API allows projects to take advantage of the successful Dynamic Services API including Declarative Services and Configuration Admin without the OSGi modularity layer. Hence it provides a gradual migration path towards a full features OSGi 

#### OSGi Runtime

![gravia-osgi-runtime](./wiki/images/gravia-osgi-runtime.png)

