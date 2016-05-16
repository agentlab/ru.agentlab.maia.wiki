A goal represents some desired state of environment. For agent it is means state of its belief base.

In MAIA goal is desired OWL belief about some individual. OWL axioms may be one of:
* ObjectPropertyAssertion;
* DataPropertyAssertion;
* ClassAssertion - special ObjectPropertyAssertion about individual classification;

If agent desire multiple assertions about come individual you should use so called "defined classes". It is class defined as `owl:Restriction`:

```owl
:RedThing
  a owl:Class ;
  owl:equivalentClass
    [ a owl:Restriction ;
      owl:onProperty :color ;
      owl:hasValue red^^<http://www.w3.org/2001/XMLSchema#string>
    ] 
```

Reasoner can automatically establish whether an individual is a member of a defined class; for primitive classes membership has to be stated explicitly. (See <http://www.cs.vu.nl/~guus/public/owl-restrictions/>)

When defined class was asserted in agent belief base we can use it to define a goal as ClassAssertion:

```owl
:SomeIndividual a :RedThing
```

This goal means that we desire that individual `SomeIndividual` should be a `RedThing`, e.i. have property `:color` as `red`. Defined classes can have more than one property in restriction.
