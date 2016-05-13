[[/images/Plan_ClassDiagram.png|align=center]]

Each plan is defined as java method with annotations `@Trigger`:

	@Trigger(type = AGENT_BELIEF_ADDED, template = "?classified rdf:type ?classifier")
	@Filter(type = AGENT_HAVE_BELIEF, template = "?classifier ?b ?c")
	public void setup() {
		IMessage message = new Message();
		message.setProtocol(PROTOCOL_NAME);
		message.setConversationId(conversationId);
		message.setPerformative(SUBSCRIBE);
		messaging.send(message);
	}

Each `@Filter` annotation define internal state of agent to be checked to execute plan.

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