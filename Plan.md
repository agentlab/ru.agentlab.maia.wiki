* [Role lifecycle annotations](./Plan#role-lifecycle-annotations)
* [Trigger on events annotations](./Plan#trigger-on-events-annotations)
  * [Belief Base events](./Plan#belief-base-events)
  * [Goal Base events](./Plan#goal-base-events)
  * [Role Base events](./Plan#role-base-events)
  * [Message Queue events](./Plan#message-queue-events)
* [Filter on state annotations](./Plan#filter-on-state-annotations)
* [Other annotations](./Plan#other-annotations)

## Role lifecycle annotations

MAIA uses annotations to mark role methods from `javax.annotation` package:
* `@PostConstruct` - invoked once after role added to agent;
* `@PreDestroy` - invoked before role removed from agent;

## Trigger on events annotations


### Belief Base events

This annotations indicate methods reacting on `IBeliefBase` of current agent. Belief lifecycle events from `ru.agentlab.maia.annotation` package:
* `@BeliefAdded` - invoked after agent added some belief;
* `@BeliefRemoved` - invoked after agent removed some belief;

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
* `@GoalAdded` - invoked after agent added some goal;
* `@GoalRemoved` - invoked after agent removed some goal;
* `@GoalFinished` - invoked after agent finished some goal;
* `@GoalFailed` - invoked after agent failed some goal;

Annotation parameters:
* `value` - goal template as triplet string. Should be in form of triplet `subject predicate object` separated by space. If any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent.

### Role Base events

Annotations reacting on role lifecycle events from `ru.agentlab.maia.annotation` package:

* `@RoleAdded` - execute after agent role added into agent; react on `RoleAddedEvent` event;
* `@RoleRemoved` - execute before agent role removed from agent; react on `RoleRemovedEvent` event;
* `@RoleResolved` - execute before agent role was resolved; react on `RoleResolvedEvent` event;
* `@RoleUnresolved` - execute when agent role can not be resolved; react on `RoleUnresolvedEvent` event;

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

<table>
  <thead>
    <tr> 
      <td><strong>Event Source</strong></td>
      <td><strong>Event</strong></td>
      <td><strong>Annotation</strong></td>
    </tr>
  </thead>
  <tr> 
    <td rowspan="2">Belief Base</td>
    <td><code>BeliefAddedEvent</code></td>
    <td><code>@BeliefAdded</code></td>
  </tr>
  <tr> 
    <td><code>BeliefRemovedEvent</code></td>
    <td><code>@BeliefRemoved</code></td>
  </tr>
  <tr> 
    <td rowspan="4">Goal Base</td>
    <td><code>GoalAddedEvent</code></td>
    <td><code>@GoalAdded</code></td>
  </tr>
  <tr> 
    <td><code>GoalRemovedEvent</code></td>
    <td><code>@GoalRemoved</code></td>
  </tr>
  <tr> 
    <td><code>GoalFinishedEvent</code></td>
    <td><code>@GoalFinished</code></td>
  </tr>
  <tr> 
    <td><code>GoalFailedEvent</code></td>
    <td><code>@GoalFailed</code></td>
  </tr>
  <tr> 
    <td rowspan="4">Role Base</td>
    <td><code>RoleAddedEvent</code></td>
    <td><code>@RoleAdded</code></td>
  </tr>
  <tr> 
    <td><code>RoleRemovedEvent</code></td>
    <td><code>@RoleRemoved</code></td>
  </tr>
  <tr> 
    <td><code>RoleResolvedEvent</code></td>
    <td><code>@RoleResolved</code></td>
  </tr>
  <tr> 
    <td><code>RoleUnresolvedEvent</code></td>
    <td><code>@RoleUnresolved</code></td>
  </tr>
  <tr> 
    <td rowspan="3">Message Queue</td>
    <td><code>MessageAddedEvent</code></td>
    <td><code>@MessageAdded</code></td>
  </tr>
  <tr> 
    <td><code>MessageRemovedEvent</code></td>
    <td><code>@MessageRemoved</code></td>
  </tr>
  <tr> 
    <td><code>MessageUnhandledEvent</code></td>
    <td><code>@MessageUnhandled</code></td>
  </tr>
</table>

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

* `@Prefix` - indicate namespace mapping used in annotation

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

[[/images/Plan_ClassDiagram.png|align=center]]