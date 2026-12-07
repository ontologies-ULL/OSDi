The **Model** class ([`osdi:Model`]({{ config.extra.osdi }}#Model)) is the central container for the entire HTA simulation. A user may create different models using the same individuals from the ontology. Individuals are then linked to the model by using the property [`osdi:includesModelItem`]({{ config.extra.osdi }}#includesModelItem) (or its inverse, [`osdi:includedByModel`]({{ config.extra.osdi }}#includedByModel)). For example, the [validation example of BD](https://github.com/ontologies-ULL/OSDi/tree/main/examples/vallejotorres2015-biotinidase) defines two models on the same knowledge: one that reproduces the assumptions of the article, and another one without the assumption that only the cases detected by screening remain asymptomatic. Each item is included only by the models that use it.

![Models](img/osdi_model.png)

Currently, **OSDi** includes four modeling paradigms: decision trees ([`osdi:DecisionTreeModel`]({{ config.extra.osdi }}#DecisionTreeModel)), Markov ([`osdi:MarkovModel`]({{ config.extra.osdi }}#MarkovModel)), discrete event simulation ([`osdi:DiscreteEventSimulationModel`]({{ config.extra.osdi }}#DiscreteEventSimulationModel)) and agent-based ([`osdi:AgentBasedModel`]({{ config.extra.osdi }}#AgentBasedModel)). The class of the model states the type of model that is requested: the knowledge (disease, progression, interventions...) is independent of the paradigm, so the same items may be used by models of different types.

Each model identifies the intervention whose value is assessed ([`osdi:hasAssessedIntervention`]({{ config.extra.osdi }}#hasAssessedIntervention)) and the interventions it is compared with ([`osdi:hasComparatorIntervention`]({{ config.extra.osdi }}#hasComparatorIntervention)). The role depends on the model: the same intervention may be a comparator in another model. All of them must have the same target (see the [interventions section](intervention.md)).

The BD analysis is structured as a decision tree model.

**TTL Example (A decision tree model for the screening of BD):**

```turtle
osdi:BD_DecisionTreeModel
    a osdi:DecisionTreeModel ;
    rdfs:label "Decision tree model for BD"@en ;
    osdi:hasDescription "Decision tree model for newborn screening of biotinidase deficiency. It compares two strategies: (1) newborn screening for biotinidase deficiency with confirmatory testing and biotin treatment, and (2) no newborn screening (clinical detection only). " ;
    osdi:hasAssessedIntervention osdi:BD_InterventionScreening ;
    osdi:hasComparatorIntervention osdi:BD_InterventionNoScreening ;
    osdi:includesModelItem osdi:BD_Disease , osdi:BD_Seizures , ... , osdi:BD_ManifestationRule , osdi:BD_ClinicalDiagnosis , ... .
```

Finally, an **Experiment** ([`osdi:Experiment`]({{ config.extra.osdi }}#Experiment)) uses a model ([`osdi:usesModel`]({{ config.extra.osdi }}#usesModel)) and declares the settings of the analysis: the discount rates for costs and effects ([`osdi:hasDiscountForCosts`]({{ config.extra.osdi }}#hasDiscountForCosts), [`osdi:hasDiscountForEffects`]({{ config.extra.osdi }}#hasDiscountForEffects)), the year of the costs ([`osdi:hasYear`]({{ config.extra.osdi }}#hasYear)) and how the disutilities of several simultaneous problems are combined ([`osdi:hasDisutilityCombinationMethod`]({{ config.extra.osdi }}#hasDisutilityCombinationMethod): ADD by default, or MAX to apply only the largest one).

**TTL Example (An experiment with the decision tree model):**

```turtle
osdi:BD_Experiment
    a owl:NamedIndividual , osdi:Experiment ;
    osdi:hasDescription "Lifetime costs (EUR of 2013) and QALYs of a Spanish birth cohort with and without newborn screening for BD, with a discount of 3 %" ;
    osdi:usesModel osdi:BD_DecisionTreeModel ;
    osdi:hasDiscountForCosts "0.03"^^xsd:double ;
    osdi:hasDiscountForEffects "0.03"^^xsd:double ;
    osdi:hasDisutilityCombinationMethod "MAX" ;
    osdi:hasYear "2013"^^xsd:short .
```
