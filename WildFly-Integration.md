Preparing WildFly
----------------

Gravia provides a patch for for WildFly as a Maven artefact

	<dependency>
		<groupId>org.jboss.gravia</groupId>
		<artifactId>gravia-container-wildfly</artifactId>
		<classifier>patch</classifier>
		<type>zip</type>
	</dependency>
  
It contains the Gravia subsystem and a number of other jars that get copied to the modules directory.

You can start WildFly with the Gravia integration like this

	[tdiesler@localhost wildfly-8.0.0.Beta1]$ bin/standalone.sh -c standalone-gravia.xml
	=========================================================================
	
	  JBoss Bootstrap Environment
	
	  JBOSS_HOME: .../wildfly-8.0.0.Beta1
	
	  JAVA: .../jdk1.7.0_25.jdk/Contents/Home/bin/java
	
	  JAVA_OPTS:  -server ...
	
	=========================================================================
	
	10:24:53,179 INFO  [org.jboss.modules] (main) JBoss Modules version 1.3.0.Final
	10:24:53,434 INFO  [org.jboss.msc] (main) JBoss MSC version 1.2.0.Beta2
	10:24:53,506 INFO  [org.jboss.as] (MSC service thread 1-6) JBAS015899: WildFly 8.0.0.Beta1 "WildFly" starting
	...
	10:24:54,538 INFO  [org.wildfly.gravia] (MSC service thread 1-7) JBAS020000: Activating Gravia Subsystem
	...
	10:24:54,736 INFO  [org.jboss.gravia.runtime] (MSC service thread 1-6) Installed: Module[org.apache.felix.scr:1.6.2]
	10:24:54,740 INFO  [org.jboss.gravia.runtime] (MSC service thread 1-6) Installed: Module[org.apache.felix.configadmin:1.6.0]
	...
	10:24:55,697 INFO  [org.jboss.as] (Controller Boot Thread) JBAS015874: WildFly 8.0.0.Beta1 "WildFly" started in 2803ms

Preparing a Deployment
----------------------

Gravia works with already resolved Modules that have a valid ClassLoader. In this case with the ClassLoader provided by WildFly.

#### Installing/Starting a Module

Before the Module becomes operational the WildFly has to do the following

1. Create the global [Runtime](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/Runtime.html) instance
2. Install the deployment as a [Module](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/Module.html) in the Runtime
3. Start the Module

This is done by intercepting the deployment and doing the necessary work in so called Deployment Unit Processors (DUP). It also means that any (JavaEE) deployment type supported by WildFly can also be a Gravia Module and hence use Gravia services. 

You can use Declarative Services and Configuration Admin in your JavaEE components.

#### Stopping Stopping/Uninstalling a Module

When a deployment gets undeployed WildFly has to do the following

1. Stop the Gravia Module
2. Uninstall the Gravia Module from the Runtime

The Gravia subsystem does this automatically in its Deployment Unit Processors.

#### Defining the Module

A Module combines a ClassLoader, a [Resource](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/Resource.html) and optional runtime headers. The Resource is the immutable set of [Capabilities](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/Capability.html)/[Requirements](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/Requirement.html) associated with the Module. The [ResourceIdentity](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/ResourceIdentity.html) is a mandatory capability for every Module.

There are various [ResourceBuilder](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/ResourceBuilder.html)s available. 

To define a Module through its Manifest and install it to the Runtime you can do this

        Runtime runtime = RuntimeLocator.getRuntime();
        ResourceBuilder resbuilder = new ManifestResourceBuilder().load(manifest);
        ManifestHeadersProvider headers = new ManifestHeadersProvider(manifest);
        Module module = runtime.installModule(classLoader, resbuilder.getResource(), headers.getHeaders());

For this to work the manifest must define the Module's identity

> Gravia-Identity: org.acme.webapp;version=1.0.0

The use of manifest is of course optional. The Resource associated with the Module could have been constructed in any other way.

#### Activating the Module

The Module headers may contain a `Module-Activator` entry that defines the FQN of a [ModuleActivator](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/ModuleActivator.html). 

In a manifest this can be defined like this

> Module-Activator: org.acme.webapp.Activator

The use of manifest is of course optional. This header could have been given in a plain Dictionary.

In the ModuleActivator you can register/lookup services, work with DS defined components, etc.