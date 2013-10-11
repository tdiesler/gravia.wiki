Preparing Tomcat
----------------

Gravia provides a patch for for Tomcat as a Maven artefact

	<dependency>
		<groupId>org.jboss.gravia</groupId>
		<artifactId>gravia-container-tomcat</artifactId>
		<classifier>patch</classifier>
		<type>zip</type>
	</dependency>
  
It contains a number of jars that get copied to the common lib folder.

Preparing a WebApp
------------------

Gravia works with already resolved modules. In this case with the WebApp ClassLoader created by Tomcat. 

#### Installing/Starting a Module

Before the WebApp becomes operational the target container (i.e. Tomcat) has to do the following

1. Create the global [Runtime](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/Runtime.html) instance
2. Install the WebApp as a [Module](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/Module.html) in the Runtime
3. Start the WebApp Module

#### Stopping Stopping/Uninstalling a Module

When a WebApp gets undeployed the target container has to do the following

1. Stop the WebApp Module
2. Uninstall the WebApp Module from the Runtime

The Tomcat integration provides provides a [ServletContextListener](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/tomcat/ApplicationActivator.html) that does all of the above - add this to your WebApp.

#### Defining the Module

A Module combines a ClassLoader, a [Resource](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/Resource.html) and optional runtime headers. The Resource is the immutable set of [Capabilities](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/Capability.html)/[Requirements](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/Requirement.html) associated with the Module. The [ResourceIdentity](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/ResourceIdentity.html) is a mandatory capability for every Module.

There are various [ResourceBuilder](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/resource/ResourceBuilder.html)s available. 

To define a Module through its Manifest and install it to the Runtime you can do this

        Runtime runtime = RuntimeLocator.getRuntime();
        ResourceBuilder resbuilder = new ManifestResourceBuilder().load(manifest);
        ManifestHeadersProvider headers = new ManifestHeadersProvider(manifest);
        Module module = runtime.installModule(classLoader, resbuilder.getResource(), headers.getHeaders());

For this to work the manifest must define the Module's identity like this

> Gravia-Identity: org.acme.webapp;version=1.0.0

#### Activating the Module

The Module headers may contain a `Module-Activator` entry that defines the FQN of a [ModuleActivator](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/ModuleActivator.html). 

In a manifest this can be defined like this

> Module-Activator: org.acme.webapp.Activator

In the ModuleActivator you can register/lookup services, work with DS defined components, etc.

Writing Tests
------------- 

For the Tomcat integration we use the managed [Arquillian Tomcat Container](http://arquillian.org/blog/tags/tomcat) 

A typical test case would look like this

    @RunWith(Arquillian.class)
    public class TomcatModuleLifecycleTestCase {
    
        @Deployment
        public static WebArchive deployment() {
            final WebArchive archive = ShrinkWrap.create(WebArchive.class, "simple.war");
            archive.addClasses(ApplicationActivator.class);
            archive.setManifest(new Asset() {
                @Override
                public InputStream openStream() {
                    ManifestBuilder builder = new ManifestBuilder();
                    builder.addIdentityCapability(archive.getName(), "1.0.0");
                    return builder.openStream();
                }
            });
            return archive;
        }

        @Test
        public void testModuleLifecycle() throws Exception {
    
            Module modA = RuntimeLocator.getRuntime().getModule(getClass().getClassLoader());
            Assert.assertEquals(Module.State.ACTIVE, modA.getState());
    
            ModuleContext context = modA.getModuleContext();
            ServiceRegistration<String> sreg = context.registerService(String.class, new String("Hello"), null);
            Assert.assertNotNull("Null sreg", sreg);
    
            String service = context.getService(sreg.getReference());
            Assert.assertEquals("Hello", service);
    
            modA.stop();
            Assert.assertEquals(Module.State.RESOLVED, modA.getState());
    
            modA.uninstall();
            Assert.assertEquals(Module.State.UNINSTALLED, modA.getState());
        }
    }
