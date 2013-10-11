Preparing the Framework
-----------------------

Gravia provides a number of bundles as Maven artefacts

        <dependency>
	        <groupId>org.jboss.gravia</groupId>
	        <artifactId>gravia-resource</artifactId>
        </dependency>
        <dependency>
	        <groupId>org.jboss.gravia</groupId>
	        <artifactId>gravia-runtime-api</artifactId>
        </dependency>
        <dependency>
	        <groupId>org.jboss.gravia</groupId>
	        <artifactId>gravia-runtime-osgi</artifactId>
        </dependency>

Preparing a Bundle
------------------

Gravia works with already resolved Bundles that have a valid ClassLoader. In this case with the ClassLoader provided by the Framework.

#### Installing/Starting a Module

Before a Module becomes operational the OSGi Runtime does the following

1. Create the global [Runtime](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/Runtime.html) instance
2. Install the Bundle as a [Module](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/Module.html) in the Runtime
3. Start the Module

This is done by tracking resolved Bundles in the Framework. Any Bundle can also be a Gravia Module

#### Stopping Stopping/Uninstalling a Module

When a bundle gets uninstalled OSGi Runtime does the following

1. Stop the Gravia Module
2. Uninstall the Gravia Module from the Runtime

#### Defining the Module

Have a look at [[Defining a Module]]

#### Activating the Module

Have a look at [[Activating a Module]]
