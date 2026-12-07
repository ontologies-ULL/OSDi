Strategies describe what is done to a health condition, and what it costs. In the [interventions section](intervention.md) we presented the detection strategies of BD and how an intervention replaces them. This section explains how to combine several strategies, how they use resources and how to describe their results.

![Strategies](img/osdi_strategy.png)

### 9.1. Rules of strategies

Several strategies can be combined with a **combination rule** (see the [disease progression section](progression.md)), which is then inferred to be a **StrategyCombinationRule** ([`osdi:StrategyCombinationRule`]({{ config.extra.osdi }}#StrategyCombinationRule)) and can be used wherever a strategy is expected (as the strategy of a health condition, as the next strategy or as a replacement strategy):

  * A [`osdi:CoexistentCombinationRule`]({{ config.extra.osdi }}#CoexistentCombinationRule) applies all its strategies, which may be of different types (e.g., a treatment and a follow-up).
  * A [`osdi:AlternativeCombinationRule`]({{ config.extra.osdi }}#AlternativeCombinationRule) applies one of its strategies, according to their proportions ([`osdi:hasProportionWithinGroup`]({{ config.extra.osdi }}#hasProportionWithinGroup)) or conditions; it may include a null option (no strategy).
  * A [`osdi:SequentialCombinationRule`]({{ config.extra.osdi }}#SequentialCombinationRule) applies its strategies one after another.

A [`osdi:Group`]({{ config.extra.osdi }}#Group) only classifies items: since OSDi 1.4, a group of strategies is no longer a strategy.

For example, once diagnosed, a profound case is treated with biotin and followed up for life. A hearing loss is treated either with a cochlear implant (severe cases) or with hearing aids (the rest).

**TTL Example (Rules of strategies):**

```turtle
osdi:BD_ProfoundBD_Development
    osdi:hasStrategy osdi:BD_ProfoundManagement .

osdi:BD_ProfoundManagement
    a owl:NamedIndividual , osdi:CoexistentCombinationRule ;
    osdi:hasDescription "Treatment and follow-up of a diagnosed profound case" ;
    osdi:hasCombinedItem osdi:BD_ProfoundBiotin , osdi:BD_ProfoundFollowUp .

osdi:BD_HearingLoss
    osdi:hasStrategy osdi:BD_ClinicalDiagnosis , osdi:BD_HearingLossTreatment .

osdi:BD_HearingLossTreatment
    a owl:NamedIndividual , osdi:AlternativeCombinationRule ;
    osdi:hasDescription "A cochlear implant for the severe cases, or hearing aids for the rest" ;
    osdi:hasCombinedItem osdi:BD_CochlearImplant , osdi:BD_HearingAids .

osdi:BD_CochlearImplant
    a owl:NamedIndividual , osdi:LineOfTherapy ;
    osdi:hasCost osdi:BD_CochlearImplantCost ;
    osdi:hasProportionWithinGroup osdi:BD_SevereHearingLossProportion .   # the hearing aids take the rest
```

### 9.2. Health technologies and guidelines

**Health technologies** ([`osdi:HealthTechnology`]({{ config.extra.osdi }}#HealthTechnology)) are the drugs, tests, devices or visits used by a strategy ([`osdi:usesHealthTechnology`]({{ config.extra.osdi }}#usesHealthTechnology)). They define the use of resources: each health technology has its unit cost, and the guideline states how many units are used. **Guidelines** ([`osdi:Guideline`]({{ config.extra.osdi }}#Guideline)) describe how a strategy or a health technology is applied ([`osdi:hasGuideline`]({{ config.extra.osdi }}#hasGuideline)): the dose, how often (applications per period, [`osdi:hasFrequency`]({{ config.extra.osdi }}#hasFrequency) and [`osdi:hasPeriod`]({{ config.extra.osdi }}#hasPeriod)), for how long, when it starts and to whom (e.g., age limits). A **CompositeGuideline** ([`osdi:CompositeGuideline`]({{ config.extra.osdi }}#CompositeGuideline)) is made up of sub-guidelines ([`osdi:hasSubGuideline`]({{ config.extra.osdi }}#hasSubGuideline)), and it is also a combination rule of its sub-guidelines, which states how they combine. For example, oral biotin is taken twice a day, and hearing aids are changed every 4 years up to 16 years of age and every 6 years thereafter.

**TTL Example (Guidelines):**

```turtle
osdi:BD_ProfoundBiotin
    a owl:NamedIndividual , osdi:LineOfTherapy ;
    osdi:usesHealthTechnology osdi:BD_Biotin ;
    osdi:hasGuideline osdi:BD_BiotinProfoundGuideline .

osdi:BD_BiotinProfoundGuideline
    a owl:NamedIndividual , osdi:Guideline ;
    osdi:hasDescription "10 mg of oral biotin per day (two 5-mg tablets), for life" ;
    osdi:hasFrequency osdi:BD_TwoApplications ;
    osdi:hasPeriod osdi:BD_OneDayPeriod .

osdi:BD_Biotin
    a owl:NamedIndividual , osdi:HealthTechnology ;
    osdi:hasDescription "A 5-mg tablet of oral biotin" ;
    osdi:hasCost osdi:BD_BiotinTabletCost .   # 0.09075 EUR of 2013 (3.63 per box of 40)

osdi:BD_HearingAids
    a owl:NamedIndividual , osdi:LineOfTherapy ;
    osdi:usesHealthTechnology osdi:BD_HearingAid ;
    osdi:hasGuideline osdi:BD_HearingAidsSchedule .

osdi:BD_HearingAidsSchedule
    a owl:NamedIndividual , osdi:CompositeGuideline , osdi:SequentialCombinationRule ;
    osdi:hasSubGuideline osdi:BD_HearingAidsUntil16 , osdi:BD_HearingAidsAfter16 ;
    osdi:hasFirst osdi:BD_HearingAidsUntil16 .

osdi:BD_HearingAidsUntil16
    a owl:NamedIndividual , osdi:Guideline ;
    osdi:hasFrequency osdi:BD_OneApplication ;
    osdi:hasPeriod osdi:BD_FourYearPeriod ;
    osdi:hasMaxApplicationAge osdi:BD_Age16 ;
    osdi:hasNext osdi:BD_HearingAidsAfter16 .

osdi:BD_HearingAidsAfter16
    a owl:NamedIndividual , osdi:Guideline ;
    osdi:hasFrequency osdi:BD_OneApplication ;
    osdi:hasPeriod osdi:BD_SixYearPeriod .
```

With this information, the annual cost of the biotin (730 tablets per year) is derived from the unit cost of the tablet and the guideline, instead of being calculated beforehand, as in the calculated parameter of the [parameters section](parameter.md#44-calculated-parameters). Both options are valid, but describing the use of resources allows for updating the unit costs, or changing the guideline, without changing any formula.

### 9.3. Outcomes and adverse events

Strategies may also describe their **outcomes** ([`osdi:hasStrategyOutcome`]({{ config.extra.osdi }}#hasStrategyOutcome)): mutually exclusive results, each one with its risk, the strategy that follows it, its payoffs and effects, and whether it resolves the health condition. Treatment outcomes ([`osdi:TreatmentOutcome`]({{ config.extra.osdi }}#TreatmentOutcome)) include the success and the failure of a strategy ([`osdi:SuccessOutcome`]({{ config.extra.osdi }}#SuccessOutcome), [`osdi:FailureOutcome`]({{ config.extra.osdi }}#FailureOutcome)); detection outcomes ([`osdi:DetectionOutcome`]({{ config.extra.osdi }}#DetectionOutcome)) are positive, negative or inconclusive. There are short forms for the most common cases: [`osdi:failsIf`]({{ config.extra.osdi }}#failsIf), [`osdi:followedOnSuccessBy`]({{ config.extra.osdi }}#followedOnSuccessBy) and [`osdi:followedOnFailureBy`]({{ config.extra.osdi }}#followedOnFailureBy) for treatments, and the sensitivity and specificity for detection strategies. Finally, a strategy may cause **adverse events** ([`osdi:hasAdverseEvent`]({{ config.extra.osdi }}#hasAdverseEvent), [`osdi:AdverseEvent`]({{ config.extra.osdi }}#AdverseEvent)), with a risk per application of the strategy. The [validation example of Evans et al. (1997)](https://github.com/ontologies-ULL/OSDi/tree/main/examples/evans1997-migraine) uses outcomes, rules of alternative strategies with a null option and relapses after the response.
