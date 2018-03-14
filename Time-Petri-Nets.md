### Model Features

Time Petri nets impose an interval [a,b] of required values for the
firing of each transition. The semantics is strong: each transition
must be fired when the upper bound of its firing interval is
reached. It is also non-deterministic: any value can be selected from
the firing interval. This allows different interleavings when multiple
transitions are enabled with overlapping firing intervals.

Firing intervals are added to a transition as a `TimedTransitionFeature`:

```java
t3.addFeature(new TimedTransitionFeature("5", "15"));
```

Note how the earliest firing time (5) and latest firing time (15) are
specified as strings (and not `int` or `double` instances) to avoid
approximations. The firing interval can also be unbounded:

```java
t3.addFeature(new TimedTransitionFeature("5", "inf"));  // equivalent:
t3.addFeature(new TimedTransitionFeature(new OmegaBigDecimal("5"),
    OmegaBigDecimal.POSITIVE_INFINITY));
```

### Analysis Engines

The library supports the analysis of the **state class graph** of a
TPN. Each node of the graph encodes a continuous set of states with
the same marking and different values for transition timers (encoded
as a Difference Bound Matrix); edges are associated with transition
firings and successor nodes encode all the states that can be reached
through the firing (from some state of the predecessor).

The analysis can be configure through the builder of `TimedAnalysis` objects:

``` java
TimedAnalysis analysis = TimedAnalysis.builder().includeAge(true).build();
SuccessionGraph graph = analysis.compute(pn, marking);  // runs the analysis

System.out.printf("The graph has %d state classes and %d edges.%n",
    graph.getStates().size(), graph.getSuccessions().size());

State root = graph.getState(graph.getRoot());
Marking rootMarking = root.getFeature(PetriStateFeature.class).getMarking();
DBMZone rootTimings = root.getFeature(TimedStateFeature.class).getDomain();
System.out.printf("The root node has marking %s and timer values: %n%s",
    rootMarking, rootTimings);
```

The available options when building `TimedAnalysis` are:
- `includeAge(boolean)`: whether or not to add `Variable.AGE` to track
  the absolute time of the last firing (false by default).
- `markRegenerations(boolean)`: whether or not to mark regenerations
  on the state class graph (for STPN models, false by default).
- `excludeZeroProb(boolean)`: whether or not to exclude firings with
  zero probability (for STPN models, false by default).
- `policy(Supplier<EnumerationPolicy>)`: to use a custom policy to
  select the next state (FIFO by default).
- `stopOn(Supplier<StopCriterion>)`: to stop the analysis on some
  nodes (never by default).
- `stopOn(MarkingCondition)`: to use a simple `MarkingCondition` as stop criterion.