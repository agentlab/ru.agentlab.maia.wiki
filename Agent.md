TODO

## Architecture overview

According to BDI architecture agent contains:
* Belief Base
* Goal Base
* Plan Base
* Message Queue
* Event Queue

[[/images/Agent_CompositeDiagram.png|align=center]]

### Agent states

[[/images/Agent_StateDiagram.png|align=center]]

* `UNKNOWN` - indicate that agent initially created; agent move to this state immediately after construction;
* `DEPLOYED` - indicate that agent deployed into container and have context to resolve dependencies; agent move to this state when invoke `IContainer::set(key, IAgent)`; in this state agent can inject all dependencies of roles;
* `UNRESOLVED` - indicate that not all role dependencies are resolved, agent need some services to execute;
* `ACTIVE` - indicate that agent is started and added into scheduling process; agent move to this state when invoke `IAgent::start()`; also this state indicates that all role dependencies are resolved;
* `WAITING` - indicate that agent have no events to react and removed from scheduling process; agent move to this state when scheduler detect that `IEventQueue::isEmpty()` returns `true`;
* `TERMINATED` - indicate that agent was stopped; agent move to this state when invoke `IAgent::stop()`; in this state agent will be in the container unless `IContainer::remove(key)` will be invoked;


### Reasoning cycle

1. Check agent state is ACTIVE


## Implementation overview

