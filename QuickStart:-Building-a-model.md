### Building a model

All models (PN, TPN, STPN) include the fundamental elements of Petri
nets, places and transitions (classes `Place` and `Transition`). These
are added to `PetriNet` instances together with `Precondition`,
`Postcondition` and `InihibitorArc` instances.

```java
PetriNet pn = new PetriNet();     // creates an empty Petri net

Place p0 = pn.addPlace("p0");     // adds places and transitions
Place p1 = pn.addPlace("p1");
Place p3 = pn.addPlace("p3");
Transition t0 = pn.addTransition("t0");
Transition t1 = pn.addTransition("t1");

pn.addPrecondition(p0, t0);       // t0 moves a token from p0 to p1
pn.addPostcondition(t0, p1)

pn.addPrecondition(p1, t1);       // t1 moves a token back from p1 to p0
pn.addPostcondition(t1, p0)

pn.addInhibitorArc(p3, t1);       // p3 must be empty for t1 to be enabled

Marking marking = new Marking();  // a new marking (initially empty)
marking.addTokens(p0, 1);
```

Additional requirements for the enabling of a transition can be
specified using an `EnablingFunction` feature:

```java
t3.addFeature(new EnablingFunction("p4 == p5+p6"));
```

Additional token moves after the firing of a transition can be added
using a `PostUpdater` feature:

```java
t3.addFeature(new PostUpdater("p5 = p1+p2; p2 = 0", pn));
```
To add model-specific features and apply the available analysis methods, check the documentation for:
- [Time Petri Nets](Time-Petri-Nets) (only minimum/maximum firing time of transitions)
- [Stochastic Time Petri Nets](Stochastic-Time-Petri-Nets) (distribution over firing time values)
- [Generalized Stochastic Petri Nets](Generalized-Stochastic-Petri-Nets) (only exponential or zero firing times)
