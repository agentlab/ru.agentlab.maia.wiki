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

* `UNKNOWN` - indicate that agent initially created;
* `DEPLOYED` - indicate that agent deployed into container and have context to resolve dependencies;
* `ACTIVE` - indicate that agent is started and added into scheduling process;
* `WAITING` - indicate that agent have no events to react and removed from scheduling process;
* `TERMINATED` - indicate that agent was stopped;


### Reasoning cycle

1. Check agent state is ACTIVE


## Implementation overview

