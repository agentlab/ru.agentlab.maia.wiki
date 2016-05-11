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

	@Trigger(type = AGENT_GOAL_ADDED, template = "init")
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