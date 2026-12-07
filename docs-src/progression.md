We will continue this section by explaining the main classes available to represent the progression of a disease.

### 3.2. Modeling Disease Progression

![Disease classes](img/osdi_disease_progression.png)

**DiseaseProgressionElement** ([`osdi:DiseaseProgressionElement`]({{ config.extra.osdi }}#DiseaseProgressionElement)) models how the disease develops. It includes two main subclasses: **ClinicalProgressionElement** ([`osdi:ClinicalProgressionElement`]({{ config.extra.osdi }}#ClinicalProgressionElement)) and **ProgressionCombinationRule** ([`osdi:ProgressionCombinationRule`]({{ config.extra.osdi }}#ProgressionCombinationRule))

**ClinicalProgressionElement** ([`osdi:ClinicalProgressionElement`]({{ config.extra.osdi }}#ClinicalProgressionElement)) allow for different level of detail and characterize the different ways in which the disease signs and symptoms occur:
  * **Development** ([`osdi:Development`]({{ config.extra.osdi }}#Development)): A specific progression pathway, such as the natural history without screening. This is also useful when little detail is provided on the specific manifestations of a disease (e.g. you just need to model mild and severe *developments*)
  * **Manifestation** ([`osdi:Manifestation`]({{ config.extra.osdi }}#Manifestation)): Specific symptoms categorized as **Acute** ([`osdi:AcuteManifestation`]({{ config.extra.osdi }}#AcuteManifestation)) (e.g., seizures, hypotonia, skin problems) or **Chronic** ([`osdi:ChronicManifestation`]({{ config.extra.osdi }}#ChronicManifestation)) (e.g., cognitive deficits, optic atrophy, hearing loss). The costs and utilities of an acute manifestation apply per episode, so they should be one-time ([`osdi:appliesOneTime`]({{ config.extra.osdi }}#appliesOneTime) set to `true`); annual costs and utilities of an acute manifestation are ignored. An acute manifestation may define how many episodes happen per year ([`osdi:hasFrequency`]({{ config.extra.osdi }}#hasFrequency)).
  * **Stage** ([`osdi:Stage`]({{ config.extra.osdi }}#Stage)): Phases in the progression of a disease, such as those used to describe an oncological condition.

All of these subclasses can be combined to create a detail view of the disease. Hence, you may define **Stages** or **Manifestations** specific to certain **Development**, and also **Manifestations** specific to certain **Stage** by using **hasSubProgression** ([`osdi:hasSubProgression`]({{ config.extra.osdi }}#hasSubProgression)). 

For more complex structures, **OSDi** defines **Combination Rules** ([`osdi:CombinationRule`]({{ config.extra.osdi }}#CombinationRule)), which combine a set of items of the same kind, its members ([`osdi:hasCombinedItem`]({{ config.extra.osdi }}#hasCombinedItem)): clinical progression elements, strategies (see the [interventions section](intervention.md)) or guidelines. A rule whose members are clinical progression elements is a **Progression Combination Rule** ([`osdi:ProgressionCombinationRule`]({{ config.extra.osdi }}#ProgressionCombinationRule)), which is inferred from its members and is itself an element of the progression. Its members are declared with **affectsProgressionElement** ([`osdi:affectsProgressionElement`]({{ config.extra.osdi }}#affectsProgressionElement)), the subproperty of [`osdi:hasCombinedItem`]({{ config.extra.osdi }}#hasCombinedItem) for clinical progression elements. The context of the rule is the common parent of its members ([`osdi:hasSubProgression`]({{ config.extra.osdi }}#hasSubProgression)) or, if they have none, the disease. A rule must be asserted as one of these classes:
  * **CoexistentCombinationRule** ([`osdi:CoexistentCombinationRule`]({{ config.extra.osdi }}#CoexistentCombinationRule)) describes a set of progressions (manifestations, stages...) that may occur simultaneously (e.g. retinopathy and nephropathy in diabetes). It states explicitly the default behaviour: clinical progression elements that no rule combines are independent processes.
  * **AlternativeCombinationRule** ([`osdi:AlternativeCombinationRule`]({{ config.extra.osdi }}#AlternativeCombinationRule)) describes a set of progressions (manifestations, stages...) that are mutually exclusive, i.e., they can not occur simultaneously (e.g. mild and severe forms of a disease). It describes heterogeneity, not a change over time: each individual gets one of the members when entering the context of the rule, and keeps it. The member is chosen by its proportion ([`osdi:hasProportionWithinGroup`]({{ config.extra.osdi }}#hasProportionWithinGroup)) or by its applicability conditions. With proportions, at most one member may lack it and takes the rest. The rule may also include a "none of the above" option by setting the **hasNullOption** ([`osdi:hasNullOption`]({{ config.extra.osdi }}#hasNullOption)) property to true (`hasNullProgression` in version 1.3). If some individuals start in one member and later progress to another, use an alternative rule plus a pathway with an origin (see the [pathways section](pathway.md)).
  * **SequentialCombinationRule** ([`osdi:SequentialCombinationRule`]({{ config.extra.osdi }}#SequentialCombinationRule)) describes a set of progressions (stages, phases...) that happen one after another: each new step replaces the former. The risk of each step after the first one is the risk of moving to it from the previous step, while the individual is in the previous step; the duration of a step ([`osdi:hasDuration`]({{ config.extra.osdi }}#hasDuration)) is its maximum time in it. The members of this rule must be **Ordered Model Items** ([`osdi:OrderedModelItem`]({{ config.extra.osdi }}#OrderedModelItem)), linked with [`osdi:hasNext`]({{ config.extra.osdi }}#hasNext) and [`osdi:hasPrevious`]({{ config.extra.osdi }}#hasPrevious). The **SequentialCombinationRule** points to the first item by means of the **hasFirst** ([`osdi:hasFirst`]({{ config.extra.osdi }}#hasFirst)) property.

A **Group** ([`osdi:Group`]({{ config.extra.osdi }}#Group)) only classifies items (e.g., all the eye-related manifestations of diabetes): it does not combine them.

Let's start by representing the specific manifestations: seizures or skin problems are acute problems, and they are therefore, modeled as **AcuteManifestations**. Conversely, hearing loss or cognitive deficit should be treated as **ChronicManifestations**.

**TTL Example (manifestations):**

```turtle
osdi:BD_Seizures
    a osdi:AcuteManifestation ;
    rdfs:label "Seizures due to BD"@en ,
               "Crisis epilépticas debidas a DB"@es ;
    osdi:hasDescription "Acute seizures occurring in untreated or late-treated profound biotinidase deficiency, usually within the first year of life."@en .

osdi:BD_SkinProblems
    a osdi:AcuteManifestation ;
    rdfs:label "Skin problems due to BD"@en ,
               "Problemas cutáneos debidos a DB"@es ;
    osdi:hasDescription "Cutaneous manifestations (eg dermatitis, rash) associated with profound biotinidase deficiency in infancy."@en .

osdi:BD_HearingLoss
    a osdi:ChronicManifestation ;
    rdfs:label "Sensorineural hearing loss due to BD"@en ,
               "Hipoacusia neurosensorial debida a DB"@es ;
    osdi:hasDescription "Long-term sensorineural hearing loss attributed to untreated or late-treated profound biotinidase deficiency, considered an irreversible chronic complication in the model."@en .

osdi:BD_CognitiveDeficit
    a osdi:ChronicManifestation ;
    rdfs:label "Cognitive deficit due to BD"@en ,
               "Déficit cognitivo debido a DB"@es ;
    osdi:hasDescription "Long-term cognitive impairment attributed to untreated profound biotinidase deficiency."@en .
```

Since all the manifestations can occur simultaneously, they could be combined with a **CoexistentCombinationRule**. This is optional, since it is the default behaviour, but it makes the intention explicit.

**TTL Example (rule for coexistent disease progressions):**

```turtle
osdi:BD_ManifestationRule
    a osdi:CoexistentCombinationRule ;
    rdfs:label "Set of manifestations for BD"@en ,
               "Conjunto de manifestaciones para DB"@es ;
    osdi:hasDescription "Set of acute and chronic manifestations for untreated profound biotinidase deficiency. Any combination (including none) is allowed in the decision model."@en ;
    osdi:affectsProgressionElement osdi:BD_Seizures ,
                                   osdi:BD_SkinProblems ,
                                   osdi:BD_HearingLoss ,
                                   osdi:BD_CognitiveDeficit .
```


The two forms for BD (profound and partial) can be treated in many different ways in a model: we could define two different populations for each of the forms, and we could even consider them as different diseases. However, in this tutorial, we will consider them as **Developments** of an **AlternativeCombinationRule**: each newborn with BD has either the profound form, with its proportion ([`osdi:hasProportionWithinGroup`]({{ config.extra.osdi }}#hasProportionWithinGroup)), or the partial form, which takes the rest.

The manifestations that only appear in the profound form are linked to its development by means of [`osdi:hasSubProgression`]({{ config.extra.osdi }}#hasSubProgression): they can only appear while the development is active.

**TTL Example (Developments for forms of DB):**

```turtle
osdi:BD_ProfoundBD_Development
    a osdi:Development ;
    rdfs:label "Reference development of profound BD without screening"@en ;
    # One third of the cases of BD are profound
    osdi:hasProportionWithinGroup osdi:BD_ProfoundProportion ;
    # The manifestations of the profound form
    osdi:hasSubProgression osdi:BD_Seizures ,
                           osdi:BD_SkinProblems ,
                           osdi:BD_HearingLoss ,
                           osdi:BD_CognitiveDeficit .

osdi:BD_PartialBD_Development
    a osdi:Development ;
    rdfs:label "Reference development of partial BD without screening"@en .

osdi:BD_Forms
    a osdi:AlternativeCombinationRule ;
    rdfs:label "Forms of BD"@en ;
    osdi:hasDescription "A newborn with BD has either the profound or the partial form (the partial one takes the rest)"@en ;
    osdi:affectsProgressionElement osdi:BD_ProfoundBD_Development ,
                                   osdi:BD_PartialBD_Development .
```

A clinical progression element without a risk characterization ([`osdi:hasRiskCharacterization`]({{ config.extra.osdi }}#hasRiskCharacterization)) that is not a member of an **AlternativeCombinationRule** is always present in its context: it appears as soon as its context holds (within its ages, if any; see [`osdi:hasOnsetAge`]({{ config.extra.osdi }}#hasOnsetAge) and [`osdi:hasEndAge`]({{ config.extra.osdi }}#hasEndAge)). In an **AlternativeCombinationRule** with proportions, the member without proportion (at most one) takes the remaining probability, unless the rule has a null option.

In general, it is also recommended to link the disease with all the progression elements.

**TTL Example (adding the progressions to the disease):**

```turtle
osdi:BD_Disease
    a osdi:InheritedDisease ,
      osdi:RareDisease ;
    rdfs:label "Biotinidase deficiency"@en ,
               "Deficiencia de biotinidasa"@es ;
    osdi:hasDescription "Inherited metabolic disorder caused by deficiency of the biotinidase enzyme. The decision model distinguishes profound and partial biotinidase deficiency, each with its own untreated reference development."@en ;
    osdi:hasProgressionElement osdi:BD_ProfoundBD_Development ,
                               osdi:BD_PartialBD_Development ,
                               osdi:BD_Forms ,
                               osdi:BD_ManifestationRule ,
                               osdi:BD_Seizures ,
                               osdi:BD_SkinProblems ,
                               osdi:BD_HearingLoss ,
                               osdi:BD_CognitiveDeficit .
```

To see how to numerically characterize the risk of a manifestation or any other disease progression, please refer to the [parameters section](parameter.md#42-adding-uncertainty-to-parameters). 

To see how to create more complex patterns to characterize the disease progression, please refer to the [pathways section](pathway.md).
