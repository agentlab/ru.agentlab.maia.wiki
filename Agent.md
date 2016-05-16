* [Overview](./Agent#overview)
* [Agent states](./Agent#agent-states)
* [Execution cycle](./Agent#execution-cycle)

## Overview

According to BDI architecture agent contains:
* Belief Base
* Goal Base
* Plan Base
* Message Queue
* Event Queue

[[/images/Agent_CompositeDiagram.png|align=center]]

## Agent states

[[/images/Agent_StateDiagram.png|align=center]]

* `UNKNOWN` - agent initially created;

   Agent move to this state immediately after construction;
   
* `DEPLOYED` - agent deployed into container; 

   Agent move to this state when invoke `IContainer::set(key, IAgent)`; in this state agent can inject all dependencies of roles;
   
* `UNRESOLVED` - not all role dependencies are resolved, agent need some services to execute;

* `ACTIVE` - agent is started and added into scheduling process; 

   Agent move to this state when invoke `IAgent::start()`; also this state indicates that all role dependencies are resolved;

* `WAITING` - agent have no events to react and was removed from scheduling process;

   Agent move to this state when scheduler detect that `IEventQueue::isEmpty()` returns `true`;
   
* `TERMINATED` - agent was stopped;

   Agent move to this state when invoke `IAgent::stop()`. In this state agent will be in the container unless `IContainer::remove(key)` will be invoked;


## Execution cycle

[[/images/Agent_ActivityDiagram.png|align=center]]

1. Check agent state is ACTIVE;
2. Select some `IMessage` from `IMessageQueue`;
3. Select some `IEvent` from `IEventQueue`;
4. Find relevant plans;
5. Find applicable plans;
6. If any applicable plan exists than execute plan body of the plan;
7. If belief base was changed than start reasoning new facts;

[[/images/Agent_ClassDiagram.png|align=center]]


To define agent in MAIA you should create Role definition and add it to 

```java
IContainer container = ...
// Create empty dummy agent
IAgent agent = new Agent();
// Add roles to agent
agent.addRole(HelloWorld.class);
agent.addRole(SomeRole1.class);
agent.addRole(SomeInitiator.class);
agent.addRole(SomeResponder.class);
...
// All roles will be initiated after putting
// agent to container.
agent.deployTo(container);
// Resolve all dependencies of all roles
agent.resolveAll();
// Start execution of agent.
agent.start();
```
