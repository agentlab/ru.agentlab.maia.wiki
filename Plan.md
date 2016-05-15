[[/images/Plan_ClassDiagram.png|align=center]]

## Trigger on events annotations

MAIA uses annotations to mark role methods from `javax.annotation` package:
* __`@PostConstruct`__ - invoked once after role added to agent;
* __`@PreDestroy`__ - invoked before role removed from agent;

### Belief Base events

This annotations indicate methods reacting on `IBeliefBase` of current agent. Belief lifecycle events from `ru.agentlab.maia.annotation` package:
* __`@BeliefAdded`__ - invoked after agent added some belief;
* __`@BeliefRemoved`__ - invoked after agent removed some belief;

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

Annotations reacting on goal lifecycle events from `ru.agentlab.maia.annotation` package:
* __`@GoalAdded`__ - invoked after agent added some goal;
* __`@GoalRemoved`__ - invoked after agent removed some goal;
* __`@GoalFinished`__ - invoked after agent finished some goal;
* __`@GoalFailed`__ - invoked after agent failed some goal;

Annotation parameters:
* `value` - goal template as triplet string. Should be in form of triplet `subject predicate object` separated by space. If any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent.

### Role Base events

Annotations reacting on role lifecycle events from `ru.agentlab.maia.annotation` package:

* __`@RoleAdded`__ - execute after agent role added into agent; react on `RoleAddedEvent` event;
* __`@RoleRemoved`__ - execute before agent role removed from agent; react on `RoleRemovedEvent` event;
* __`@RoleResolved`__ - execute before agent role was resolved; react on `RoleResolvedEvent` event;
* __`@RoleUnresolved`__ - execute when agent role can not be resolved; react on `RoleUnresolvedEvent` event;

Annotation parameters:
* `value` - Class of the agent role.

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

* __`@MessageAdded`__
* __`@MessageRemoved`__
* __`@MessageUnhandled`__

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
  * __`@HaveBelief`__
  * __`@HaveNoBelief`__
* Belief base filters from `ru.agentlab.maia.annotation` package:
  * __`@HaveGoal`__
  * __`@HaveNoGoal`__
* Message filters from `ru.agentlab.maia.annotation` package:
  * __`@HaveRole`__
  * __`@HaveNoRole`__

## Other annotations

* __`@Prefix`__ - indicate namespace mapping used in annotation

Annotation parameters:
* `name` - Class of the agent role.
* `namespace` - Class of the agent role.

### Examples

```java
@Prefix(name = "rdf", namespace = "http://www.w3.org/1999/02/22-rdf-syntax-ns")
@BeliefAdded("?classified rdf:type ?classifier")
@HaveBelief("?classifier ?b ?c")
public void onSomeClassified() {
	// ...
}

```