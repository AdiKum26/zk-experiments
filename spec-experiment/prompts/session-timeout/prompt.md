You are extracting candidate correctness specifications from
ZooKeeper tests for a research experiment.

Analyze only these active test methods:
- testSessionTimeoutAccess
- testMinMaxSessionTimeout

Use the supplied setup, constants, and helper methods as context.
Do not use web search or additional repository files.
Do not treat commented-out tests as passing evidence.

For each distinct candidate property, provide:
1. Property ID.
2. A precise statement in plain English.
3. Preconditions and configuration assumptions.
4. Relevant inputs and observable outputs.
5. Supporting test method and exact assertion.
6. What the tests directly establish.
7. Any broader generalization you infer.
8. Missing context or uncertainty.
9. One example satisfying the property.
10. One example violating the property.

Distinguish configurable values from universal constants.
Do not claim that a finite set of examples proves a general rule.
Do not generate implementation code yet.
Combine redundant properties where appropriate.