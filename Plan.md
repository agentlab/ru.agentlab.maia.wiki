[[/images/Plan_ClassDiagram.png|align=center]]

## Trigger on events annotations

MAIA uses annotations to mark role methods from `javax.annotation` package:
* `@PostConstruct` - indicate method that should be invoked once after role added to agent;
* `@PreDestroy` - indicate method that should be invoked before role removed from agent;

### Belief Base events

This annotations indicate methods reacting on `IBeliefBase` of current agent. Belief lifecycle events from `ru.agentlab.maia.annotation` package:
* `@BeliefAdded` - indicate method that should be invoked after agent added some belief;
* `@BeliefRemoved` - indicate method that should be invoked after agent removed some belief;
  
Annotation parameters:
* `value` - belief template as triplet string. Should be in form of triplet `subject predicate object` separated by space. If any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent. 

Any variables declared in the template string are accessible by injection with `@Named` annotation:

```java
@BeliefAdded("?classifier ?b ?c")
public void onSomeClassified(
	@Named("classifier") String classifier, 
	@Named("b") String b, 
	@Named("c") String c) {
	// ...
}
```
  
### Goal Base events

Goal lifecycle events from `ru.agentlab.maia.annotation` package:
* `@GoalAdded` - indicate method that should be invoked after agent added some goal;
* `@GoalRemoved` - indicate method that should be invoked after agent removed some goal;
* `@GoalFinished` - indicate method that should be invoked after agent finished some goal;
* `@GoalFailed` - indicate method that should be invoked after agent failed some goal;

Annotation parameters:
* `value` - goal template as triplet string. Should be in form of triplet `subject predicate object` separated by space. If any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent. 

### Role Base events

Role lifecycle events from `ru.agentlab.maia.annotation` package:

* `@RoleAdded` - execute after agent role added into agent;
* `@RoleRemoved` - execute before agent role removed from agent;
* `@RoleResolved` - execute before agent role was resolved;
* `@RoleUnresolved` - execute when agent role can not be resolved;

Annotation parameters:
* `Class<?> value()`

```java
@RoleAdded(HelloWorld.class)
public void onRoleAdded() {
	// ...
}

@RoleResolved(HelloWorld.class)
public void onRoleResolved() {
	// ...
}
```

### Message Queue events

To mark method execute on events from `ru.agentlab.maia.annotation` package:

* `@MessageAdded`
* `@MessageRemoved`
* `@MessageUnhandled`

Annotation parameters:
  * `String performative() default ""`;
  * `String protocol() default ""`;
  * `String sender() default ""`;
  * `String replyTo() default ""`;
  * `String content() default ""`;
  * `String replyWith() default ""`;
  * `String inReplyTo() default ""`;
  * `String encoding() default ""`;
  * `String language() default ""`;
  * `String ontology() default ""`;
  * `long replyByInMillisec() default -1`;
  * `String conversationId() default ""`;
  * `long postTimeStamp() default -1`;
  
```java
@MessageAdded(performative = "INFORM", protocol = "FIPA-SUBSCRIPTION")
public void onInform(IMessage message) {
	// ...
}

@MessageAdded(performative = "REFUSE", protocol = "FIPA-SUBSCRIPTION")
public void onRefuse(IMessage message) {
	// ...
}
```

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
@BeliefAdded("?classified rdf:type ?classifier")
@HaveBelief("?classifier ?b ?c")
public void onSomeClassified() {
	// ...
}

```