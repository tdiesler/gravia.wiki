This document seeks to explain and document all Gravia specific META-INF/MANIFEST.MF metadata and the usage and meaning.

At least one of the headers _Gravia-Enabled_ or _Gravia-Identity_ must exist in the MANIFEST.MF for the Gravia subsystem to interpret the deployment as being Gravia aware.

It is also possible for runtime implementations to make any arbitrary JAR Gravia aware by building the relevant metadata from other information, the code (classes) inside the JAR itself does not have to directly interact with any Gravia API to participate as a module that other client modules can consume.

### Gravia-Enabled

The value is expected to be the boolean value "true".  This allows the module to indicate it is Gravia aware without needing to provide a Gravia-Identity header.

This header is considered to be deprecated.  [FIXME explain why, and how things changed over time in respect of it]

### Gravia-Identity

The value is expected to be an arbitrary string, it is recommended that it be based on java namespace naming conventions.  The version information is recommended to be provided by optional.

Example value "Gravia-Identity: com.domain.myproject;version=1.0.0"

The version numbers are expected to confirm to OSGi version value rules.

If this header is no present, and module is deemed to be Gravia aware, the Gravia subsystem will compute a default identity label based on the standard OSGi headers, "

### Gravia-IdentityRequirement

### Gravia-Capability

### Gravia-Requirement

### Module-Activator

The value of this header is set to a fully qualified class name of a concrete class found inside the deployment unit's direct classpath.  This class must implement the org.jboss.gravia.runtime.ModuleActivator interface.  See JavaDoc for more information.

