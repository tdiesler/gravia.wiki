The Module headers may contain a `Module-Activator` entry that defines the FQN of a [ModuleActivator](http://tdiesler.github.io/gravia/1.0/apidocs/org/jboss/gravia/runtime/ModuleActivator.html). 

In a manifest this can be defined like this

> Module-Activator: org.acme.webapp.Activator

The use of manifest is of course optional. This header could have been given in a plain Dictionary.

In the ModuleActivator you can register/lookup services, work with DS defined components, etc.