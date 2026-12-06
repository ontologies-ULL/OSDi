# Changes in OSDi

## OSDi 1.4

OSDi 1.4 describes how a disease progresses as transitions between the elements of its progression, with a meaning that does not depend on the type of model. It unifies the rules that combine progressions, strategies and guidelines. The changes have been implemented and validated with JaDES (jades-hta: 645 tests, all passing), which generates both decision trees and discrete event simulations from them. A complete reasoner (HermiT) finds OSDi 1.4 and all the test and example ontologies consistent.

### Transitions: the canonical form of the progression

A `Pathway` is a transition towards a clinical progression element, towards death (`DeathTransition`) or out of its origin (`ExitTransition`). It declares:

- **its origin** (`hasOrigin`): the transition only applies while the individual is in the origin, and ends it (e.g., from liver fibrosis F2 to F3);
- **its conditions** (`requires`, `requiresHistoryOf`, `requiresNoHistoryOf`, `requiresAbsenceOf`), which must all hold at the same time. `requires` means "present now", whatever the type of element; `requiresHistoryOf` means "had it at some moment";
- **the event that triggers it**, if any (`isTriggeredBy`), with a probability per event (e.g., mastoiditis in each episode of otitis);
- **the elements that end when it happens** (`endsClinicalProgression`), and **the pathways it overrides** (`overridesPathway`);
- **its risk** (`hasTransitionRisk`), with relative modifiers (`hasRiskModifier`), or a time in its origin (`hasDuration`).

The usual ways of writing a progression keep their meaning and are short forms of the canonical one:

- **The risk parameter of an element.** It is a pathway without conditions that every other pathway of the element overrides: the parameter is the risk when none of the pathways applies.
- **`supersedesClinicalProgression`.** It ends the superseded element and, if it goes in only one direction, prevents it from appearing again. A symmetric pair means "the last one replaces the previous one".
- **An element without risk.** It appears once, as soon as its context holds (`Constant_Duration0`).
- **`InstantDeathEffect`.** It is a death transition upon the onset of the element.

Several pathways towards the same element are independent risks that compete. Transitions backwards and cycles are valid knowledge (e.g., heart failure classes that go up and down).

### The time reference of a risk

Each risk declares what it measures:

- a probability over a period (`DI_Probability` with `hasReferencePeriod`, in years);
- a probability over the lifetime within the context and the age window of the element (`DI_LifetimeProbability`, new);
- a rate per year (`DI_Rate`, new);
- a time to event;
- a probability per triggering event.

An incidence with a reference period is a cumulative incidence. A proportion used as a risk is a lifetime probability. A risk without a time reference is still valid, but its reference is not declared, and each tool states how it interprets it.

### Death

A `DeathTransition` (`hasDeathTransition`, from the disease) is a disease-specific mortality that competes with the background mortality of the population. Its origin and conditions are optional. `IncreasedMortalityRateEffect` and `LifeExpectancyReductionEffect` still modify the background mortality.

### Combination rules

`CombinationRule` (alternative, coexistent or sequential) combines items of the same kind, its members (`hasCombinedItem`): clinical progression elements, strategies or guidelines.

- **Alternatives describe heterogeneity, not a transition.** Each individual gets one member when entering the context, and keeps it. A member takes its share by its proportion (`hasProportionWithinGroup`) or by its applicability conditions. The rule may have a null option (`hasNullOption`; `hasNullProgression` is its name in 1.3).
- **In a sequence, each step's risk is that of moving from the previous step.** The duration of a step is the maximum time in it.
- **A `StrategyCombinationRule` can be used wherever a strategy is expected:** `hasStrategy`, the next strategy of an outcome, and a replacement. Examples are two alternative treatments with their proportions, or biotin together with a follow-up.
- **A `CompositeGuideline` is a combination rule of its sub-guidelines.** It is asserted as alternative, coexistent or sequential; e.g., hearing aids every 4 years up to 16 years of age and every 6 years thereafter.
- **A `Group` only classifies items.** It has no behaviour.

### Other additions

- `DI_RiskDifference`: as the magnitude of an effect, it is subtracted from the affected probability.
- The effect of an outcome on a one-time payoff of the episode that it resolves applies to that episode.

### Deprecated

- `hasSubGuidelineCombination` and `GuidelineCombinationMode` with its values: assert the composite guideline as a combination rule.
- `GroupableModelItemWithProportion`: proportions belong to the members of alternative combination rules.
- `hasNullProgression`: use `hasNullOption`.

### Changes of meaning

- **A group of strategies is no longer a strategy.** Use a `StrategyCombinationRule`, coexistent if its strategies apply together.
- **The risk parameter of an element with pathways is the risk "otherwise".** It is not an additional risk that competes with the pathways.
- **`requires` on an acute manifestation means "during its episode".** The pathway is evaluated in each episode.
- **A symmetric pair of `supersedesClinicalProgression` does not block the reappearance** of either element.
- **A risk without a time reference** is reported as such by the tools.

### Individuals and examples

- **`individuals/PBD.ttl` and `individuals/T1DM.ttl`** import OSDi 1.4.
  - PBD detects with a coexistent rule of strategies instead of a group.
  - T1DM uses the canonical vocabulary: risk modifiers for HbA1c, the transition from microalbuminuria to macroalbuminuria with an origin, the coronary events as alternatives under coronary heart disease, and reference periods of 1 year.
- **`examples/evans1997-migraine`** imports OSDi 1.4 and represents the knowledge behind the tree of the article instead of its structure. The rescue of an attack without relief is a rule of alternatives with a null option, and the relief is an outcome that cancels the loss of the attack.
- **New `examples/vallejotorres2015-biotinidase`**: Vallejo-Torres et al. (2015), newborn screening for biotinidase deficiency. Two models of the same knowledge:
  - the decision tree of the article, which JaDES reproduces within 1 % in the costs per arm and 4.7 % in the ICER, for documented reasons;
  - the knowledge without the assumption of the article.

## OSDi 1.3.1

OSDi 1.3.1 revises 1.3 without breaking changes: every model that was valid in OSDi 1.3 is still valid and means the same. It fixes some axioms and comments, and it separates clearly what the knowledge means from how a tool generates a model from it. The changes have been validated with JaDES (jades-hta: 378 tests, all passing), and a complete reasoner (HermiT) finds OSDi 1.3.1 and all the test and example ontologies consistent.

### Corrections

- `isSubProgressionOf` is now declared as the inverse of `hasSubProgression`, so a sub-progression can be declared from the parent or from the child.
- `Disease` no longer has the restriction `hasRiskCharacterization only (Parameter or Pathway)`. It suggested a use that makes the ontology inconsistent, since the domain of `hasRiskCharacterization` (adverse events and clinical progression elements) is disjoint with `Disease`. The occurrence of a disease is described by its epidemiological parameters (`hasEpidemiologicalParameter`).
- `hasOnsetAge` and `hasEndAge` state their meaning: ages of the individual (not times since the start of the model) that delimit the window in which a clinical progression element can appear and has effect. An element without risk appears at its onset age, and an onset age below the initial age of the population means that the element appeared before the model starts.
- `affectsProgressionElement` is the only way to declare the members of a progression combination rule; using `hasProgressionElement` with a rule as subject is deprecated.

### Knowledge, not models

OSDi represents knowledge independently of the type of model. The comments now describe only what the knowledge means; how a decision tree or a simulation is generated from it (assumptions, approximations, limitations) is the responsibility of each tool, as the header of the ontology states. For JaDES, see its `docs/generadores`.

- The classes of models (`DecisionTreeModel`, `DiscreteEventSimulationModel`, `MarkovModel`) express the type of model that the user requests; the same knowledge may be generated as different types of model.
- Clarified meanings, previously written for a specific type of model:
  - an acute manifestation with a risk and a frequency: the risk is the probability that the individual suffers it, and the frequency (episodes per year) applies to those who suffer it;
  - the success of a strategy without its own risk happens when the health condition ends (its duration, modified by the effects);
  - several effects on the same parameter are applied in a fixed order (replace, multiply, subtract), and at most one effect can replace a parameter;
  - an increased mortality rate multiplies the mortality rate of the individual, before any life expectancy reduction; a hazard ratio on a time to event multiplies its hazard;
  - the chain of strategies that follow an outcome may go back to a strategy already applied (e.g., a retreatment after a relapse);
  - the time horizon of an experiment is measured since the start of the model, and an intervention is active during the whole time horizon.

### Individuals and examples

`individuals/PBD.ttl`, `individuals/T1DM.ttl` and the example `examples/evans1997-migraine` import OSDi 1.3.1; their content does not change.

## OSDi 1.3

OSDi 1.3 makes the ontology able to describe the strategies, outcomes and side effects of the interventions of a health economic evaluation, and fixes the semantics of what an intervention targets. All the changes have been implemented and validated with decision trees in JaDES (jades-hta): 104 test models whose expected results were computed by hand, 34 malformed models that must be rejected for the right reason, and a first validation example of a published study, Evans et al. (1997), whose cost-effectiveness ratio JaDES reproduces (CAD 29 363 per QALY, against 29 366 in the article). A complete reasoner (HermiT) finds OSDi 1.3 and all the test and example ontologies consistent.

### What is new

- **Target of an intervention** (`hasIntervention` / `isInterventionOf`, now between `HealthCondition` and `Intervention`): every intervention has exactly one target, the disease or an element of its progression. Time 0 is the moment when the intervention is applied: every patient presents the target, and the intervention is active during the whole simulation. With an acute target, every patient starts with an episode. Compared interventions have the same target.
- **Strategies of an intervention** are declared as effects that replace the strategies of a health condition (`StrategyReplacementEffect`, `hasReplacementStrategy`). `Intervention` no longer declares `hasStrategy`.
- **Effect magnitudes**: the data item types of the magnitude and of the affected parameter define how an effect applies (relative risks and hazard ratios on the equivalent rate, odds ratios on the odds, differences, replacements). New `DI_HazardRatio` and `DI_OddsRatio`, with their STATO references.
- **Strategy outcomes** (`StrategyOutcome`, with `TreatmentOutcome` — `SuccessOutcome`, `FailureOutcome` — and `DetectionOutcome` — positive, negative, inconclusive): mutually exclusive outcomes with their risk, evaluation time, next strategy, payoffs, effects and resolution of the health condition. `failsIf` (now also towards a health condition), `followedOnSuccessBy`, `followedOnFailureBy` and `resolvesOnSuccess` are short forms. Relapses after the response are the failure of a follow-up strategy.
- **Adverse events** (`AdverseEvent`, `hasAdverseEvent`, `isOccurrenceOf`): problems caused by a strategy, with a mandatory risk per application, one-time payoffs, and effects such as death or the failure of the strategy.
- **Detection**: `detects`, `hasSensitivity`, `hasSpecificity` and `hasTemporaryThreshold` belong to detection strategies, not to interventions. The disease detected by a detection intervention is its target.
- **Payoffs per episode**: one-time utilities are QALY losses (a negative loss is a gain); the costs and utilities of an acute manifestation apply per episode.
- New currency `Currency_CanadianDollar`, and clarified comments of `hasTimeHorizon`, `hasFrequency`, `hasDuration`, `appliesOneTime`, `isDisutility` and `hasProportionWithinGroup`.
- Every class and property has its comment in English and Spanish, with some spelling fixes; `GroupableModelItemWithProportion` gets its own label and comment.

### Individuals and examples

- `individuals/PBD.ttl` and `individuals/T1DM.ttl` import OSDi 1.3 and follow its changes (strategies as replacement effects, detection in the strategies, the scale of the gamma distributions). The IRI of `T1DM.ttl` is fixed (`https://w3id.org/ontologies-ULL/OSDi/individuals/T1DM`), and `individuals/catalog-v001.xml` resolves OSDi 1.3 with the copy at the root of the repository.
- New `examples/`: validation examples of published studies, each one with its ontology, the expected results and the decisions of representation (see `examples/README.md`). The first one is Evans et al. (1997), `examples/evans1997-migraine`.

### Breaking changes

- `hasStrategy` on an intervention: use a `StrategyReplacementEffect`.
- `detects`, `hasSensitivity`, `hasSpecificity` and `hasTemporaryThreshold` on an intervention: move them to its detection strategy.
- The scale of a gamma distribution is now `hasThetaParameter` (mean = shape × scale); OSDi 1.2 called it `hasLambdaParameter`, although lambda usually denotes the rate. Rename the property in your gamma distributions; the value does not change. `hasLambdaParameter` remains the rate of an exponential distribution and the mean of a Poisson distribution.
- An intervention shared by the models of different diseases: since it has exactly one target, a reasoner infers that the diseases are the same individual. Give each model its own interventions.

### What the discrete event simulation of JaDES does not implement yet

JaDES rejects (as unsupported) or ignores some features of OSDi 1.3 in discrete event simulations; decision trees support them:

- strategy outcomes (`hasStrategyOutcome`, `failsIf`), adverse events and guidelines in the strategies of a model (rejected), and therefore relapses after the response;
- detection: the sensitivity and specificity of the detection strategy of each arm are read, but no tests are scheduled, so detection costs are not applied and there is no clinical diagnosis;
- developments and combination rules of progressions (developments are not simulated; a development as a target is rejected);
- the instant death of the progressions, and more than one cost or utility of the same kind in a health condition or an intervention (only the first one is used).

### Documented divergences between decision trees and discrete event simulations

- **Acute target**: a decision tree evaluates a single episode, the one at time 0, and ignores the frequency of the episodes; a simulation also simulates the next episodes, and applies the one-time payoffs of the intervention with each of them.
- **Acute manifestations**: a tree counts one episode or, with a frequency, multiplies the one-time payoffs by the expected number of episodes; a simulation counts every episode.
- **Progressions without risk** are always present in their context in a tree; in a simulation, only through an initial proportion. Trees do not support initial proportions.
- **Effects**: a simulation only applies the effects caused by an intervention; a tree also applies those of the disease and its progressions.
- **Time horizon**: a tree uses it as declared; a simulation rounds it to whole years.
- `Pathway` is only supported in simulations.
