Container contains Services and Artifacts shared between all agents.

A container can have child containers to separate different implementations of the same service.

[[/images/Container.png|align=center]]

We use UML notation with next color scheme: 
* Gray - containers;
* Green - services and artifacts; 
* Yellow - agents;

Containers are used to store services for Dependency Injection mechanism.
When agent is deployed into the container all it's roles