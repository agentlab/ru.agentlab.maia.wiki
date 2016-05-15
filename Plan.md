[[/images/Plan_ClassDiagram.png|align=center]]

## Trigger on events annotations

MAIA uses annotations to mark Role methods from `javax.annotation` package:
* `@PostConstruct`
* `@PreDestroy`

##### Belief Base event annotations

Belief lifecycle events from `ru.agentlab.maia.annotation` package:
  * `@BeliefAdded`
  * `@BeliefRemoved`
  
All belief-aware annotations have parameters:

  * `subject` - template string, if start with `?` then used as variable;
  * `predicate` - template string, if start with `?` then used as variable;
  * `object` - template string, if start with `?` then used as variable;
  
##### Goal Base event annotations

Goal lifecycle events from `ru.agentlab.maia.annotation` package:
  * `@GoalAdded`
  * `@GoalRemoved`
  * `@GoalFinished`
  * `@GoalFailed`
  
All goal-aware annotations have parameters:

  * `subject`
  * `predicate`
  * `object`
  
##### Role Base event annotations

Role lifecycle events from `ru.agentlab.maia.annotation` package:

  * `@RoleAdded` - execute after agent role added into agent;
  * `@RoleRemoved` - execute before agent role removed from agent;
  * `@RoleResolved` - execute before agent role was resolved;
  * `@RoleUnresolved` - execute when agent role can not be resolved;
  
All role-aware annotations have parameters:

  * `value` - class representing agent role;
  
##### Message Queue event annotations

To mark method execute on events from `ru.agentlab.maia.annotation` package:

  * `@MessageAdded`
  * `@MessageRemoved`
  * `@MessageUnhandled`
  
All message-aware annotations have parameters:

  * `performative` default "";
  * `protocol` default "";
  * `sender` default "";
  * `replyTo` default "";
  * `content` default "";
  * `replyWith` default "";
  * `inReplyTo` default "";
  * `encoding` default "";
  * `language` default "";
  * `ontology` default "";
  * `replyByInMillisec` default -1;
  * `conversationId` default "";
  * `postTimeStamp` default -1;

## Filter on state annotations

Filters:
* Belief base filters from `ru.agentlab.maia.annotation` package:
  * `@HaveBelief`
  * `@HaveNoBelief`
* Belief base filters from `ru.agentlab.maia.annotation` package:
  * `@HaveGoal`
  * `@HaveNoGoal`
* Message filters from `ru.agentlab.maia.annotation` package:
  * `@HaveRole`
  * `@HaveNoRole`
  
## Other annotations


* `@Prefix(name, namespace)` - indicate namespace mapping used in annotation
  
### Examples

```java
@Prefix(name = "rdf", namespace = "http://www.w3.org/1999/02/22-rdf-syntax-ns")
@BeliefAdded(subject = "?classified", predicate = "rdf:type", object = "?classifier")
@HaveBelief(subject = "?classifier", predicate = "?b", object = "?c")
public void onSomeClassified() {
	// ...
}

@RoleAdded(HelloWorld.class)
public void onRoleAdded() {
	// ...
}

@RoleResolved(HelloWorld.class)
public void onRoleResolved() {
	// ...
}

@MessageAdded(performative = "INFORM", protocol = "FIPA-SUBSCRIPTION")
public void onInform(IMessage message) {
	// ...
}

@MessageAdded(performative = "REFUSE", protocol = "FIPA-SUBSCRIPTION")
public void onRefuse(IMessage message) {
	// ...
}
```