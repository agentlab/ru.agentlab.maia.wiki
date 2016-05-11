## JaCaMo way

[JaCaMo](http://jacamo.sourceforge.net/) is a combination of:
* Jason – for programming autonomous agents
* Cartago – for programming environment artifacts
* Moise – for programming multi-agent organisations

To create an agent in JaCaMo, you need to create a AgentSpeak `.asl` file:

```agentspeak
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


## MAIA way
