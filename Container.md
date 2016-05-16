* [Overview](./Container#overview)
* [Implementation overview](./Container#implementation-overview)
  * [Dependency Injection](./Container#dependency-injection)

## Overview

Container contains Services and Artifacts shared between all agents.

A container can have child containers to separate different implementations of the same service.

[[/images/Container_CompositeDiagram.png|align=center]]

Containers are used to store services for Dependency Injection mechanism.
When agent is deployed into the container then all it's dependencies are resolved to services from the container. When resolving dependency container injector try to find appropriate service by it's type or string name and if injector fails then delegate the finding to the child container.


## Implementation overview

[[/images/Container_ClassDiagram.png|align=center]]

### Dependency Injection

Every container have special service implementing `ru.agentlab.maia.IInjector` interface to resolve dependencies.

Every field annotated with `@javax.inject.Inject` will be resolved by it's type. 
Also you can use `@javax.inject.Named` annotation to find service by String key. It is suitable if you need to have several services with the same type into container.