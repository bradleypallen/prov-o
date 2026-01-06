# PROV-O Dialectical State

This repository tracks the dialectical development of positions on the [PROV-O ontology](https://www.w3.org/TR/prov-o/) through structured Socratic dialogue.

## Bilateral Structure

Positions are tracked as a **bilateral state**: `[Commitments : Denials]`

- **Commitments** (left): Propositions asserted as true
- **Denials** (right): Propositions rejected as false

A **sequent** `X ⊢ Y` claims that the state `[X : Y]` is *incoherent*—that asserting everything in X while denying everything in Y is self-defeating.

This follows [Restall's bilateral approach](https://consequently.org/writing/multipleconclusions/) where denial is primitive, not reducible to asserting negation.

---

## Current State Summary

| Category | Count |
|----------|-------|
| Active Commitments | 28 |
| Active Denials | 16 |
| Open Challenges | 4 |
| Open Tensions | 0 |

---

## Commitments (+)

### Core Types

| # | Commitment |
|---|------------|
| #1 | Entity is a class representing things with fixed aspects that can be described |
| #2 | Activity is a class representing something that occurs over a period of time and acts upon or with entities |
| #3 | Agent is a class representing something that bears responsibility for an activity or entity |
| #6 | Entity, Activity, and Agent are the three core types; all other PROV classes elaborate these |

### Disjointness

| # | Commitment |
|---|------------|
| #4 | Agent and Entity are not disjoint |
| #5 | Agent and Activity are not disjoint |

### Generation and Usage

| # | Commitment |
|---|------------|
| #7 | wasGeneratedBy relates an Entity to the Activity that generated it |
| #8 | Generation marks the completion of an entity's production; the entity becomes available for use after generation |
| #9 | used relates an Activity to an Entity that the activity utilized |
| #10 | Usage occurs before or during an activity and represents the activity being informed by the entity |

### Derivation

| # | Commitment |
|---|------------|
| #11 | wasDerivedFrom relates an Entity to another Entity from which it was derived |
| #12 | Derivation can be asserted without specifying the intermediate activity, generation, or usage |
| #13 | Derivation subtypes include Revision, Quotation, and PrimarySource |

### Attribution and Association

| # | Commitment |
|---|------------|
| #14 | wasAttributedTo relates an Entity to an Agent responsible for it |
| #15 | Attribution implies an unspecified generation activity associated with the agent |
| #16 | wasAssociatedWith relates an Activity to an Agent responsible for it |
| #17 | actedOnBehalfOf relates an Agent to another Agent on whose behalf the first acted |

### Influence and Qualification

| # | Commitment |
|---|------------|
| #18 | wasInfluencedBy is a superrelation encompassing generation, usage, derivation, attribution, association, delegation, and others |
| #19 | All specific PROV relations are subtypes of influence |
| #20 | All influence relations can be qualified by reifying them as entities |
| #21 | Qualified relations allow additional attributes including time, location, and role to be attached |

### Temporal Optionality

| # | Commitment |
|---|------------|
| #22 | Time attributes are optional on all relevant classes |
| #23 | Valid provenance can be expressed without any temporal information |

### Bundles

| # | Commitment |
|---|------------|
| #24 | A Bundle is a named set of provenance descriptions |
| #25 | A Bundle is itself an Entity, allowing provenance of provenance |

### Specialization and Alternation

| # | Commitment |
|---|------------|
| #26 | specializationOf relates an Entity to a more general Entity of which it is a complete, precise, specialized version |
| #27 | alternateOf relates Entities that are alternate presentations of the same thing |
| #28 | specializationOf and alternateOf are binary relations that cannot be qualified |

---

## Denials (−)

### Scope Boundaries

| # | Denial |
|---|--------|
| #35 | PROV-O core defines domain-specific subtypes of Entity, Activity, or Agent |
| #36 | Author, Contributor, Curator, and Publisher are primitive classes in PROV-O |
| #37 | PROV-O defines workflow or process orchestration constructs |

### Completeness and Termination

| # | Denial |
|---|--------|
| #38 | Provenance must be complete to be valid |
| #39 | Provenance chains must terminate |

### Temporal Requirements

| # | Denial |
|---|--------|
| #40 | Temporal information is required for valid provenance |

### Agent Semantics

| # | Denial |
|---|--------|
| #41 | An agent must possess intentionality |
| #42 | Responsibility entails moral responsibility |

### Entity Semantics

| # | Denial |
|---|--------|
| #43 | Entities are restricted to digital artifacts |

### Derivation Semantics

| # | Denial |
|---|--------|
| #44 | Derivation requires causal sufficiency |

### Disjointness

| # | Denial |
|---|--------|
| #45 | Entity, Activity, and Agent are mutually disjoint |

### Attribution

| # | Denial |
|---|--------|
| #46 | Attribution requires an explicit generation activity |

### Expressiveness Boundaries

| # | Denial |
|---|--------|
| #47 | Provenance assertions can express negation |
| #48 | Provenance assertions can express uncertainty or probability |
| #49 | Provenance includes access control or visibility constraints |

### Identity

| # | Denial |
|---|--------|
| #50 | PROV-O defines identity conditions for entities across time |

---

## Open Challenges

### #30: What is the disjointness status of Entity and Activity?

You commit that Agent/Entity are not disjoint (#4) and Agent/Activity are not disjoint (#5). **But you have not stated whether Entity and Activity are disjoint.**

- If yes: why this asymmetry?
- If no: what would be an example of something that is both Entity and Activity?
- If agnostic: is this deliberate underspecification?

### #31: What does 'fixed aspects' mean for Entity?

Commitment #1 defines Entity as "things with fixed aspects that can be described."

- Fixed relative to what? Time? Description? Absolute?
- How does this relate to specializationOf (#26)?
- If aspects change, does the entity become a different entity?

### #32: How can valid provenance lack temporal information if Generation and Usage are temporal events?

You commit to Generation marking "completion" and Usage occurring "before or during" an activity (#8, #10), yet claim valid provenance needs no temporal information (#23).

- Is untimed provenance asserting a temporal event occurred without specifying when?
- Or is it something weaker—mere dependency?
- What is the atemporal meaning of "generation"?

### #33: What grounds the asymmetry of attribution implying activity while association does not imply entity?

Commitment #15: Attribution implies an unspecified generation activity associated with the agent.

- Is there a symmetric implication for association?
- Why not define attribution *as* this expansion?
- Can entities without generation be attributed?

---

## Issue Labels

| Label | Description |
|-------|-------------|
| `commitment` | An asserted proposition (left side of state) |
| `denial` | A denied proposition (right side of state) |
| `challenge` | Socratic challenge awaiting response |
| `tension` | Detected incoherence in dialectical state |
| `question` | An open research question |
| `resolved` | Addressed and closed |
| `retracted` | Position withdrawn |
| `background` | Methodological or framework position |
| `empirical` | Empirical claim |
| `normative` | Normative or values claim |
| `literature-grounded` | Position with literature support |

---

## Navigation

- [All Commitments](../../issues?q=is%3Aissue+is%3Aopen+label%3Acommitment)
- [All Denials](../../issues?q=is%3Aissue+is%3Aopen+label%3Adenial)
- [Open Challenges](../../issues?q=is%3Aissue+is%3Aopen+label%3Achallenge)
- [Open Tensions](../../issues?q=is%3Aissue+is%3Aopen+label%3Atension)
- [Resolved Issues](../../issues?q=is%3Aissue+label%3Aresolved)

---

*Last updated: 2025-01-06*
