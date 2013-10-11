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
