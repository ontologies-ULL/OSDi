When the risk of a disease progression ([`osdi:hasRiskCharacterization`]({{ config.extra.osdi }}#hasRiskCharacterization)) can be characterized as a deterministic or probabilistic value (a probability, a rate, a time to event...) it is straightforward to use a **Parameter** ([`osdi:Parameter`]({{ config.extra.osdi }}#Parameter)). A simple example on how to do so was depicted in the [parameters section](parameter.md#42-adding-uncertainty-to-parameters).

However, sometimes, the risk is not only a number. The risk may apply only at certain ages, only to individuals who present (or have had) other problems, or only upon an event; an element may lead to another one, ending it; and several competing risks may lead to the same health problem. **Pathways** ([`osdi:Pathway`]({{ config.extra.osdi }}#Pathway)) allow for the modeling of such more complex "triggers" for a progression. A clinical progression element may have one or more pathways as its risk characterization: each pathway is a different way of reaching the element, and they compete with each other.

![Pathways](img/osdi_pathway.png)

### The risk of a pathway

A pathway declares its risk with [`osdi:hasTransitionRisk`]({{ config.extra.osdi }}#hasTransitionRisk) (at most one). For compatibility with previous versions, a pathway without [`osdi:hasTransitionRisk`]({{ config.extra.osdi }}#hasTransitionRisk) and with a single parameter ([`osdi:hasParameter`]({{ config.extra.osdi }}#hasParameter)) uses that parameter as its risk. As for any risk, the data item type of the parameter declares what it measures (a probability over a period, a lifetime probability, a rate, a time to event...; see the [parameters section](parameter.md#45-time-reference-of-risks)). Relative parameters that modify the base risk, usually depending on attributes of the individual (e.g., a relative risk that depends on the HbA1c level), are declared with [`osdi:hasRiskModifier`]({{ config.extra.osdi }}#hasRiskModifier).

A pathway may also restrict the ages in which it applies, by means of [`osdi:hasOnsetAge`]({{ config.extra.osdi }}#hasOnsetAge) and [`osdi:hasEndAge`]({{ config.extra.osdi }}#hasEndAge). For example, in the BD model the cognitive deficit of an untreated profound case appears in the second year of life, when it becomes apparent. Since the cognitive deficit is already a sub-progression of the profound development (see the [disease progression section](progression.md)), the pathway does not need to require it.

**TTL Example (Pathway to cognitive deficit):**

```turtle
osdi:BD_CognitiveDeficit_Pathway
    a owl:NamedIndividual , osdi:Pathway ;
    rdfs:label "Pathway to cognitive deficit"@en ;
    osdi:hasDescription "Onset of cognitive deficit (developmental delay) in an untreated profound case, in the second year of life, when it becomes apparent"@en ;
    osdi:hasTransitionRisk osdi:BD_CognitiveDeficit_Risk ;
    osdi:hasOnsetAge osdi:BD_Age1 ;
    osdi:hasEndAge osdi:BD_Age2 .
```

Hence, instead of directly using the parameter, the manifestation would make reference to this pathway:

**TTL Example (Modification of the manifestation to use the pathway):**

```turtle
osdi:BD_CognitiveDeficit
    a osdi:ChronicManifestation ;
    rdfs:label "Cognitive deficit due to BD"@en ;
    osdi:hasRiskCharacterization osdi:BD_CognitiveDeficit_Pathway .
```

A clinical progression element may have both a risk parameter and one or more pathways: then, the parameter is the risk when none of the pathways applies.

### Origin and conditions

A pathway may start from another clinical progression element, its *origin* ([`osdi:hasOrigin`]({{ config.extra.osdi }}#hasOrigin)): the pathway only applies while the individual is in its origin, and the origin ends when the transition happens (e.g., from liver fibrosis F2 to F3). A pathway has at most one origin: transitions from several origins are declared as several pathways.

A pathway may also declare *conditions* that must hold, all of them at the same time, for the pathway to apply:

  * [`osdi:requires`]({{ config.extra.osdi }}#requires): the individual presents the clinical progression element (or receives the intervention) at that moment. For an acute manifestation, it means during an episode, so the pathway describes a complication of the episode, with a risk per episode.
  * [`osdi:requiresHistoryOf`]({{ config.extra.osdi }}#requiresHistoryOf): the individual has had the element at some moment before, whether or not it is still present (e.g., a previous myocardial infarction increases the risk of heart failure years later).
  * [`osdi:requiresNoHistoryOf`]({{ config.extra.osdi }}#requiresNoHistoryOf): the individual has never had the element (e.g., the first episode of an acute manifestation).
  * [`osdi:requiresAbsenceOf`]({{ config.extra.osdi }}#requiresAbsenceOf): the individual does not present the element at that moment. Competing events that exclude each other are declared with pathways that require the absence of the others.

Alternative conditions (one or the other) are declared as several pathways.

### Triggering events

A pathway may be evaluated only upon an event ([`osdi:isTriggeredBy`]({{ config.extra.osdi }}#isTriggeredBy)): the onset of a clinical progression element, each episode of an acute manifestation, or the onset of a disease. Its risk is then a probability per event (e.g., the probability of mastoiditis in each episode of acute otitis media). A triggered pathway without risk always happens upon the event. Requiring an acute manifestation is a short form of being triggered by it.

### Ending elements and precedence between pathways

When a pathway happens, it may end other clinical progression elements besides its origin ([`osdi:endsClinicalProgression`]({{ config.extra.osdi }}#endsClinicalProgression)). The [`osdi:supersedesClinicalProgression`]({{ config.extra.osdi }}#supersedesClinicalProgression) property, that can be used from any [`osdi:ClinicalProgressionElement`]({{ config.extra.osdi }}#ClinicalProgressionElement) individual, is a short form to state that it replaces another one (e.g., a severe manifestation that replaces its mild form): whenever the first one appears, by any means, the second one ends; and, if the replacement is one-way, the second one cannot appear while the individual has the first one. In the [disease progression section](progression.md), we presented a structured way of creating mutually exclusive disease progressions ([`osdi:AlternativeCombinationRule`]({{ config.extra.osdi }}#AlternativeCombinationRule)); pathways and [`osdi:supersedesClinicalProgression`]({{ config.extra.osdi }}#supersedesClinicalProgression) allow for the creation of more sophisticated relationships.

Finally, a pathway may take precedence over another one ([`osdi:overridesPathway`]({{ config.extra.osdi }}#overridesPathway)): while the first one applies, the second one does not (e.g., a specific risk for individuals with a complication that replaces the general risk of the element).

### Transitions to death and exit transitions

Two kinds of pathways do not lead to a clinical progression element:

  * A **DeathTransition** ([`osdi:DeathTransition`]({{ config.extra.osdi }}#DeathTransition)) leads to death, and is linked to its disease with [`osdi:hasDeathTransition`]({{ config.extra.osdi }}#hasDeathTransition). Its risk is an absolute disease-specific mortality, which competes with the background mortality of the population; its origin and conditions are optional, and without them it applies to every individual with the disease.
  * An **ExitTransition** ([`osdi:ExitTransition`]({{ config.extra.osdi }}#ExitTransition)) ends its origin (mandatory) without leading to another element, e.g., the end of a condition when its duration ([`osdi:hasDuration`]({{ config.extra.osdi }}#hasDuration)) expires.

For example, in the BD model, untreated profound cases may die during the first year of life, after a hospitalization in a pediatric intensive care unit. The cost of the transition is a one-time cost of the event.

**TTL Example (Death transition):**

```turtle
osdi:BD_ProfoundDeath
    a owl:NamedIndividual , osdi:DeathTransition ;
    rdfs:label "Infant death of profound BD"@en ;
    osdi:hasDescription "Infant death of an untreated profound case, during the first year of life, after a hospitalization in a pediatric intensive care unit"@en ;
    osdi:hasTransitionRisk osdi:BD_DeathRisk ;
    osdi:requires osdi:BD_ProfoundBD_Development ;
    osdi:hasOnsetAge osdi:BD_Age0 ;
    osdi:hasEndAge osdi:BD_Age1 ;
    osdi:hasCost osdi:BD_IntensiveCareDeathCost .

osdi:BD_Disease
    osdi:hasDeathTransition osdi:BD_ProfoundDeath .
```
 more sophisticated relationships.