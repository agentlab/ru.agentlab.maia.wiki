Container contains Services and Artifacts shared between all agents.

A container can have child containers to separate different implementations of the same service.

[[/images/Containers.png|align=center]]

We use UML notation with next color scheme: 
* Gray - containers;
* Green - services and artifacts; 
* Yellow - agents;

Containers are used to store services for Dependency Injection mechanism.
When agent is deployed into the container then all it's dependencies are resolved to services from the container. When resolving dependency container injector try to find appropriate service by it's type or string name and if injector fails then delegate finding to child container.