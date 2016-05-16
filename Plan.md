* [Overview](./Plan#overview)
* [Trigger on events annotations](./Plan#trigger-on-events-annotations)
  * [Belief Base events annotations](./Plan#belief-base-events-annotations)
  * [Goal Base events annotations](./Plan#goal-base-events-annotations)
  * [Plan Base events annotations](./Plan#plan-base-events-annotations)
  * [Role Base events annotations](./Plan#role-base-events-annotations)
  * [Message Queue events annotations](./Plan#message-queue-events-annotations)
* [Filter on state annotations](./Plan#filter-on-state-annotations)
  * [Belief Base state annotations](./Plan#belief-base-state-annotations)
  * [Goal Base state annotations](./Plan#goal-base-state-annotations)
  * [Plan Base state annotations](./Plan#plan-base-state-annotations)
  * [Role Base state annotations](./Plan#role-base-state-annotations)
  * [Message Queue state annotations](./Plan#message-queue-state-annotations)
* [Other annotations](./Plan#other-annotations)

## Overview

Plan is a number of actions, some of which may invoke other plans. Plan In MAIA is represented as plain java code encapsulated in method, i.e. 1 plan is 1 method. But reverse is not true - only annotated methods intended to be used as plans. It means that you can use some methods to reusing into different plans without creating syntactic plan.

## Trigger on events annotations

Annotations that marked method to be used as plans we called Trigger on events annotations. They indicate some trigger event when plan supposed to be relevant.

Next table shows what annotations indicate reaction on what events:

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

### Belief Base events annotations

This annotations indicate methods reacting on `IBeliefBase` of current agent. Belief lifecycle events from `ru.agentlab.maia.annotation` package:
* `@BeliefAdded` - invoked after agent added some belief;
* `@BeliefRemoved` - invoked after agent removed some belief;

Annotation parameters:
* `value` - belief template as triplet string. Should be in form of triplet `subject predicate object` separated by space. If any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent.

Any variables declared in the template string are accessible by injection with `@Named` annotation:

```java
@BeliefAdded("?classified http://www.w3.org/1999/02/22-rdf-syntax-ns#type ?classifier")
public void onSomeClassified(
	@Named("classified") String classifier,
	@Named("classifier") String c) {
	// ...
}
```
Or with `@Prefix` annotation:

```java
@Prefix(name = "rdf", namespace = "http://www.w3.org/1999/02/22-rdf-syntax-ns")
@BeliefAdded("?classified rdf:type ?classifier")
public void onSomeClassified(
	@Named("classified") String classifier,
	@Named("classifier") String c) {
	// ...
}
```

### Goal Base events annotations

Annotations reacting on goal lifecycle events from `ru.agentlab.maia.annotation` package:
* `@GoalAdded` - invoked after agent added some goal;
* `@GoalRemoved` - invoked after agent removed some goal;
* `@GoalFinished` - invoked after agent finished some goal;
* `@GoalFailed` - invoked after agent failed some goal;

Annotation parameters:
* `value` - goal template as triplet string. Should be in form of triplet `subject predicate object` separated by space. If any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent.

### Plan Base events annotations

Annotations reacting on plan lifecycle events from `ru.agentlab.maia.annotation` package:
* `@PlanAdded` - invoked after agent added some plan;
* `@PlanRemoved` - invoked after agent removed some plan;
* `@PlanFinished` - invoked after agent finished some plan;
* `@PlanFailed` - invoked after agent failed some plan;

Annotation parameters:
* `value`

### Role Base events annotations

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

### Message Queue events annotations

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

* `@Prefix` - indicate namespace mapping used in annotation

Annotation parameters:
* `name` - Class of the agent role.
* `namespace` - Class of the agent role.

```java
@Prefix(name = "rdf", namespace = "http://www.w3.org/1999/02/22-rdf-syntax-ns")
@BeliefAdded("?classified rdf:type ?classifier")
@HaveBelief("?classifier ?b ?c")
public void onSomeClassified() {
	// ...
}
```

[[/images/Plan_ClassDiagram.png|align=center]]