![Agent](https://github.com/agentlab/ru.agentlab.maia/blob/feature/bdi/docs/ru.agentlab.maia.uml/images/Agent.png)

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