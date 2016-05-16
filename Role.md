Role incapsulates plans and initial goals and beliefs. MAIA represent role as java class with annotated methods.

[[/images/Role_CompositeDiagram.png|align=center]]

## Stateful role

Role can be stateful when some dependencies are stored in class fields. In that case this dependencies will be resolved only once when agent will be started.

[[/images/RoleStateful_ClassDiagram.png|align=center]]

Stateful `HelloWorld` role:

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

## Stateless role

Role can be stateless when all dependencies are incapsulated in method parameters. In that case this dependencies will be resolved every time agent select that plan for execution.

[[/images/RoleStateless_ClassDiagram.png|align=center]]

Stateless `HelloWorld` role:

```java
public class HelloWorld {

	@Inject
	@PostConstruct
	public void setup(IGoalBase goalBase) {
		goalBase.addGoal("init");
	}

	@Inject
	@Trigger(type = AGENT_GOAL_ADDED, template = "init")
	public void onSomeClassified(IMessageDeliveryService messaging) {
		IMessage message = new AclMessage();
		message.setContent("Hello World");
		messaging.send(message);
	}
}
```

<table>
  <thead>
    <tr> 
      <td>Event Source</td>
      <td>Event</td>
      <td>Annotation</td>
    </tr>
  </thead>
  <tr> 
    <td rowspan="2">Belief Base</td>
    <td>`BeliefAddedEvent`</td>
    <td>`@BeliefAdded`</td>
  </tr>
  <tr> 
    <td>`BeliefRemovedEvent`</td>
    <td>`@BeliefRemoved`</td>
  </tr>
</table>