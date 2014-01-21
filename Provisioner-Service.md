The Provisioner is a service that allows a client to specify a set of abstract requirements to be satisfied by the runtime. It has the complete view of Capabilities installed in the runtime plus the possible set of installable Resources from the Repository. It uses the Resolver to determine whether/which additional Resources need to be installed in the Environment to provide the requested functionality.

* **Provisioner** - Provisions the system with a set of Resources to satisfy a given set of client Requirements
* **Environment** - The Environment holds the runtime state of currently installed Resources with their associated Capabilities and Requirements
* **Resolver** - The Resolver is a stateless services that can find a consistent wiring solution for a given set of Capabilities/Requirements
* **Repository** - The Repository holds the complete set of installable Resources with their associated Capabilities and Requirements. A Repository can delegate to other Repositories to find suitable Resources.
* **Resource** - A Resource is an entity with associated Capabilities and Requirements. A Resource can be abstract to model a complex set of Capabilities/Requirements or congrete (i.e. a deployable artefact)
* **Capability** - A Capability is an abstract concept of capability that a Resource can provide.
* **Requirement** - A Requirement is an abstract concept of requirement that a Resource has in order to resolve/work in the Environment. The Resolver can only resolve a Resource when every non-optional Requirement can be wired to a respective Capability in the Runtime.