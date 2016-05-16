* [Overview](.#overview)
* [Comparison with another MAS](.#comparison-with-another-MAS)
  * [JaCaMo way](.#jacamo-way)
  * [ASTRA way](.#astra-way)
  * [MAIA way](.#maia-way)

## Overview

TODO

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

Cartago is used to define artifact. Artifact is shared object with methods. To define Artifact you should extend `cartago.Artifact` class and define methods annotated with `@OPERATION`. When artifact will be in CLASSPATH of you application than you can use it in `.asl` via <package_name>.<method_name>.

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

ASTRA uses much more Object-Oriented approach than Jason - all actions are encapsulated in modules. Executing some action means to invoke that action in particular module. Rules have same syntax as AgentSpeak but variables have type information. Also ASTRA add some imperative structures to AgentSpeak by introducing `if`, `while` and `foreach` sentences (<http://astralanguage.com/wordpress/docs/loops/>) eliminating declaring synthetic plans to achieve that flow.

ASTRA uses Cartago and EIS environment artifacts.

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

MAIA uses fully Object-Oriented approach and we assume that it is more convenient for java developers.

To define agent you should define a number of agent roles as plain java class with annotated methods and add them to agent. That roles can be reused in different agents.

Artifacts in MAIA is plain java objects deployed in the same (or in some parent) container with agent. As we use java then we can inject required artifacts with [Dependency Injection](https://en.wikipedia.org/wiki/Dependency_injection) mechanism and have all information about their methods and invoke them directly.
