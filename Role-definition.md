MAIA uses annotations to mark Role methods:
* Role lifecycle events:
  * `@OnRoleAdded` - execute after agent role added into agent;
  * `@OnRoleRemoved` - execute before agent role removed from agent;
* Belief lifecycle events:
  * `@OnBeliefClassDefinitionAdded(value)`
  * `@OnBeliefClassDefinitionRemoved(value)`
  * `@OnBeliefIndividualDefinitionAdded(value)`
  * `@OnBeliefIndividualDefinitionRemoved(value)`
  * `@OnBeliefDataPropertyAdded(template)`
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