Role incapsulates plans and initial goals and beliefs. MAIA represent role as java class with annotated methods.

## Trigger on events annotations

MAIA uses annotations to mark Role methods:
* `@PostConstruct`
* `@PreDestroy`
* Role lifecycle events:
  * `@OnRoleAdded(value)` - execute after agent role added into agent;
  * `@OnRoleRemoved(value)` - execute before agent role removed from agent;
* Belief lifecycle events:
  * `@OnBeliefClassDefinitionAdded(value)`
  * `@OnBeliefClassDefinitionRemoved(value)`
  * `@OnBeliefIndividualDefinitionAdded(value)`
  * `@OnBeliefIndividualDefinitionRemoved(value)`
  * `@OnBeliefDataPropertyAdded(template)` - execute after data property added into belief base. Template should be triple, e.g. `?a rdf:type ?c`;
  * `@OnBeliefDataPropertyRemoved(template)`
  * `@OnBeliefObjectPropertyAdded(template)`
  * `@OnBeliefObjectPropertyRemoved(template)`
  * `@Prefix(name, namespace)` - indicate namespace mapping used in annotation
* Goal lifecycle events:
  * `@OnGoalAdded(value)`
  * `@OnGoalRemoved(value)`
  * `@OnGoalFinished(value)`
  * `@OnGoalFailed(value)`
* Message lifecycle events:
  * `@OnMessageAdded`
  * `@OnMessageRemoved`

## Filter on state annotations

Filters:
* Belief base filters:
  * `@IfBeliefHaveClassDefinition(value)`
  * `@IfBeliefHaveNoClassDefinition(value)`
  * `@IfBeliefHaveIndividualDefinition(value)`
  * `@IfBeliefHaveNoIndividualDefinition(value)`
  * `@IfBeliefHaveDataProperty(template)`
  * `@IfBeliefHaveNoDataProperty(template)`
  * `@IfBeliefHaveObjectProperty(template)`
  * `@IfBeliefHaveNoObjectProperty(template)`
* Belief base filters:
  * `@IfGoalHaveDataProperty(value)`
  * `@IfGoalHaveNoDataProperty(value)`
  * `@IfGoalHaveObjectProperty(value)`
  * `@IfGoalHaveNoObjectProperty(value)`
* Message filters:
  * `@IfMessageHavePerformative(value)`
  * `@IfMessageHaveOntology(value)`
  * `@IfMessageHaveContent(template)`