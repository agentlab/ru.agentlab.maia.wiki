Welcome to the ru.agentlab.maia wiki!

* [Comparison with another MAS](./Home#comparison-with-another-MAS)
  * [JaCaMo way](./Home#jacamo-way)
  * [ASTRA way](./Home#astra-way)
  * [MAIA way](./Home#maia-way)

## Comparison with another MAS

### JaCaMo way

[JaCaMo](http://jacamo.sourceforge.net/) is a combination of:
* `Jason` - for programming autonomous agents
* `Cartago` - for programming environment artifacts
* `Moise` - for programming multi-agent organisations

To create an agent in JaCaMo, you need to create a AgentSpeak `.asl` file:

```
msg(fr,"bonjour").
msg(br,"bom dia").
msg(it,"Buon giorno").
msg(us,"Good morning").

!start.

+!start : country(C) & msg(C,M) <- .print(M).

{ include("$jacamoJar/templates/common-cartago.asl") }
{ include("$jacamoJar/templates/common-moise.asl") }
{ include("$jacamoJar/templates/org-obedient.asl") }
```

### ASTRA way

[ASTRA](http://astralanguage.com/wordpress/) is another Multi-Agent framework. It provides AgentSpeak-like DSL.

```
agent Hello {
    module Console console;

    initial !init();
 
    rule +!init() {
        console.println("hello world");
    }
}
```

### MAIA way

MAIA uses POJO (Plain Old Java Objects) to define agents.

```java
public class HelloWorld {

	@Inject
	IMessageDeliveryService messaging;

	@Inject
	IGoalBase goalBase;

	@PostConstruct
	public void setup() {
		goalBase.addGoal("init");
	}

	@GoalAdded("init")
	public void onSomeClassified() {
		IMessage message = new AclMessage();
		message.setContent("Hello World");
		messaging.send(message);
	}
}
```

To define agent in MAIA you should create Role definition and add it to 

```java
IContainer container = ...
// Create empty dummy agent
IAgent agent = new Agent();
// Add role to agent
agent.addRole(HelloWorld.class);
// All roles will be initiated after putting
// agent to container.
container.put(agent);
// Start execution of agent.
agent.start();
```
