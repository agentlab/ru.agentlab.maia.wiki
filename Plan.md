[[/images/Plan_ClassDiagram.png|align=center]]

## Trigger on events annotations

MAIA uses annotations to mark role methods from `javax.annotation` package:
* `@PostConstruct` - indicate method that should be invoked once after role added to agent.  
* `@PreDestroy` - indicate method that should be invoked before role removed from agent. 

##### Belief Base event annotations

This annotations indicate methods reacting on `IBeliefBase` of current agent. Belief lifecycle events from `ru.agentlab.maia.annotation` package:
* `@BeliefAdded` - indicate method that should be invoked after agent added some belief;  
  * `String value()` - belief template; 
* `@BeliefRemoved` - indicate method that should be invoked after agent removed some belief;  
  * `String value()` - belief template;

Belief template should be in form of triplet `subject predicate object` separated by space, if any parameter starts with `?` then is used as variable. If template will be not in form of triplet then `IllegalTemplateException` will be thrown at step of adding role to agent. 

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
  
##### Goal Base event annotations

Goal lifecycle events from `ru.agentlab.maia.annotation` package:
* `@GoalAdded`
  * `String value()` - template string, if start with `?` then used as variable;
* `@GoalRemoved`
  * `String value()` - template string, if start with `?` then used as variable;
* `@GoalFinished`
  * `String value()` - template string, if start with `?` then used as variable;
* `@GoalFailed`
  * `String value()` - template string, if start with `?` then used as variable;

##### Role Base event annotations

Role lifecycle events from `ru.agentlab.maia.annotation` package:

* `@RoleAdded` - execute after agent role added into agent;
  * `Class<?> value()`
* `@RoleRemoved` - execute before agent role removed from agent;
  * `Class<?> value()`
* `@RoleResolved` - execute before agent role was resolved;
  * `Class<?> value()`
* `@RoleUnresolved` - execute when agent role can not be resolved;
  * `Class<?> value()`

##### Message Queue event annotations

To mark method execute on events from `ru.agentlab.maia.annotation` package:

* `@MessageAdded`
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
* `@MessageRemoved`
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
* `@MessageUnhandled`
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