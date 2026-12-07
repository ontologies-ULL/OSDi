## 4. Parameters

Models require several types of parameters: probabilities, costs, utilities... Apart from the numeric value, parameters require the definition of many other properties to be appropriately used or to allow for inference. For example, the risk of suffering some kind of manifestation could be 0.3, but the utilization of this value in a model would be completely different depending on whether it is a probability over one year, a lifetime probability, a rate, an odds ratio... Besides, parameters have some kind of uncertainty associated to their values. Such uncertainty would represent variability among individuals (first-order uncertainty) or the degree of confidence on your estimates (second-order uncertainty).

Instead of using data properties to define the quantifiable values required by a model, we have created a more complex set of concepts to wrap them. Individuals representing parameters have to be able to represent, at the same time, specific types (costs, utilities...) and nature of the parameter ([`osdi:ParameterNature`]({{ config.extra.osdi }}#ParameterNature)), i.e., whether it is deterministic, calculated or involves uncertainty. Hence, multiple inheritance is expected to model some specific individuals. **Parameters** ([`osdi:Parameter`]({{ config.extra.osdi }}#Parameter)) also define a **Data Item Type** ([`osdi:DataItemType`]({{ config.extra.osdi }}#DataItemType)) by means of the [`osdi:hasDataItemType`]({{ config.extra.osdi }}#hasDataItemType) property.

![Parameters](img/osdi_parameter.png)

We will use a number of simple examples to illustrate how to properly define parameters.

### 4.1. Defining a simple deterministic value

In the original reference study, sensitivity of the screening test was assumed to be 100%. This is a good example of a deterministic parameter. As seen in the code below, the individual is a **Deterministic Parameter**. There is a specific **Data Item Type** for sensitivity ([`osdi:DI_Sensitivity`]({{ config.extra.osdi }}#DI_Sensitivity)); otherwise, a more generic type might be used ([`osdi:DI_Probability`]({{ config.extra.osdi }}#DI_Probability)). This parameter will be used by the screening strategy ([`osdi:hasSensitivity`]({{ config.extra.osdi }}#hasSensitivity), see the [interventions section](intervention.md)). It is important always to add the source of the parameter, even when it comes from an assumption. Information on the year the parameter applies to ([`osdi:hasYear`]({{ config.extra.osdi }}#hasYear)) or the geographical context ([`osdi:hasGeographicalContext`]({{ config.extra.osdi }}#hasGeographicalContext)) may be added.

**TTL Example (Constant sensitivity):**

```turtle
osdi:BD_ScreeningSensitivity
    a owl:NamedIndividual , osdi:DeterministicParameter ;
    rdfs:label "Sensitivity of the screening test"@en ;
    osdi:hasDescription "Sensitivity of the screening test for BD" ;
    osdi:hasDataItemType osdi:DI_Sensitivity ;
    osdi:hasExpectedValue "1.0"^^xsd:double ; 
    osdi:hasSource "Assumption based on the estimated from Galicia" .
```

### 4.2. Adding uncertainty to parameters

Deterministic parameters are treated as constants but, in general, we can add uncertainty by changing the nature of the parameter to first- or second-order uncertainty, i.e., by inheriting [`osdi:FirstOrderUncertaintyParameter`]({{ config.extra.osdi }}#FirstOrderUncertaintyParameter) or [`osdi:SecondOrderUncertaintyParameter`]({{ config.extra.osdi }}#SecondOrderUncertaintyParameter), respectively. Both natures define a [`osdi:hasUncertaintyCharacterization`]({{ config.extra.osdi }}#hasUncertaintyCharacterization) property to describe the uncertainty itself. The most straightforward approach is creating an individual based on the predefined **Probability Distribution Expressions** ([`osdi:ProbabilityDistributionExpression`]({{ config.extra.osdi }}#ProbabilityDistributionExpression)).

Let's suppose the probability that individuals with profound BD present seizures, as described in the reference study. Since its expected value comes from a meta-analysis of several studies, we should include second-order uncertainty when modeling this parameter. We would start by creating the individual for the parameter, that includes the expected value obtained from the meta-analysis (0.564). Since it is the probability of presenting seizures at some moment (within the window in which they may appear), its data item type is a lifetime probability ([`osdi:DI_LifetimeProbability`]({{ config.extra.osdi }}#DI_LifetimeProbability); see [time reference of risks](#45-time-reference-of-risks)).

**TTL Example (Base risk of seizures):**

```turtle
osdi:BD_Seizures_Risk
    a owl:NamedIndividual , osdi:SecondOrderUncertaintyParameter ;
    rdfs:label "Risk of seizures in profound BD"@en ;
    osdi:hasDescription "Probability of seizures in clinically diagnosed profound BD" ;
    osdi:hasDataItemType osdi:DI_LifetimeProbability ;
    osdi:hasExpectedValue "0.564"^^xsd:double ; 
    osdi:hasUncertaintyCharacterization osdi:BD_Seizures_Risk_Uncertainty ;
    osdi:hasSource "Meta-analysis from several studies as described in DOI:10.1542/peds.2014-3399" .
```

The uncertainty on the expected value of the risk of seizures can be characterized by means of a beta distribution with parameters alfa = 65 and beta = 50.

**TTL Example (Modeling of uncertainty in the risk of seizures):**

```turtle
osdi:BD_Seizures_Risk_Uncertainty
    a owl:NamedIndividual , osdi:BetaDistributionExpression ;
    rdfs:label "Uncertainty on the risk of seizures in profound BD"@en ;
    osdi:hasDescription "Characterization of the uncertainty on the probability of seizures in clinically diagnosed profound BD" ;
    osdi:hasAlfaParameter "65.0"^^xsd:double ;
    osdi:hasBetaParameter "50.0"^^xsd:double ;
    osdi:hasSource "Meta-analysis from several studies as described in DOI:10.1542/peds.2014-3399" .
```

Each probability distribution expression defines its own parameters:

| Distribution | Parameters |
| --- | --- |
| [`osdi:BernoulliDistributionExpression`]({{ config.extra.osdi }}#BernoulliDistributionExpression) | probability ([`osdi:hasProbabilityParameter`]({{ config.extra.osdi }}#hasProbabilityParameter)) |
| [`osdi:BetaDistributionExpression`]({{ config.extra.osdi }}#BetaDistributionExpression) | alpha and beta ([`osdi:hasAlfaParameter`]({{ config.extra.osdi }}#hasAlfaParameter), [`osdi:hasBetaParameter`]({{ config.extra.osdi }}#hasBetaParameter)) |
| [`osdi:GammaDistributionExpression`]({{ config.extra.osdi }}#GammaDistributionExpression) | shape k and scale theta ([`osdi:hasAlfaParameter`]({{ config.extra.osdi }}#hasAlfaParameter), [`osdi:hasThetaParameter`]({{ config.extra.osdi }}#hasThetaParameter)); mean = k * theta. A gamma expressed with a rate lambda has theta = 1 / lambda. Until version 1.2, the scale was called `hasLambdaParameter` |
| [`osdi:ExponentialDistributionExpression`]({{ config.extra.osdi }}#ExponentialDistributionExpression) | rate lambda ([`osdi:hasLambdaParameter`]({{ config.extra.osdi }}#hasLambdaParameter)); mean = 1 / lambda |
| [`osdi:PoissonDistributionExpression`]({{ config.extra.osdi }}#PoissonDistributionExpression) | mean number of events lambda ([`osdi:hasLambdaParameter`]({{ config.extra.osdi }}#hasLambdaParameter)) |
| [`osdi:NormalDistributionExpression`]({{ config.extra.osdi }}#NormalDistributionExpression) | mean and standard deviation ([`osdi:hasAverageParameter`]({{ config.extra.osdi }}#hasAverageParameter), [`osdi:hasStandardDeviationParameter`]({{ config.extra.osdi }}#hasStandardDeviationParameter)) |
| [`osdi:UniformDistributionExpression`]({{ config.extra.osdi }}#UniformDistributionExpression) | lower and upper limits ([`osdi:hasLowerLimitParameter`]({{ config.extra.osdi }}#hasLowerLimitParameter), [`osdi:hasUpperLimitParameter`]({{ config.extra.osdi }}#hasUpperLimitParameter)) |

Any distribution may also define a factor that multiplies the value ([`osdi:hasScaleParameter`]({{ config.extra.osdi }}#hasScaleParameter)) and an offset that is added afterwards ([`osdi:hasOffsetParameter`]({{ config.extra.osdi }}#hasOffsetParameter)).

Once defined, you can link the parameter with the manifestation already defined by means of the [`osdi:hasRiskCharacterization`]({{ config.extra.osdi }}#hasRiskCharacterization) property, to numerically characterize the progression. When the risk needs extra restrictions (e.g., the ages in which seizures may appear), the manifestation would use a pathway instead (see the [pathways section](pathway.md)).

**TTL Example (Including the parameter in the manifestation):**

```turtle
osdi:BD_Seizures
    a osdi:AcuteManifestation ;
    rdfs:label "Seizures due to BD"@en ,
               "Crisis epilépticas debidas a DB"@es ;
    osdi:hasDescription "Acute seizures occurring in untreated or late-treated profound biotinidase deficiency, usually within the first year of life."@en ;
    osdi:hasRiskCharacterization osdi:BD_Seizures_Risk .
```

Uncertainty can also be expressed as a combination of parameters. For example, you could express the lower and upper values of a confidence interval or add a standard deviation. 

### 4.3. Costs and utilities

**Cost** ([`osdi:Cost`]({{ config.extra.osdi }}#Cost)) parameters require a year and can only use data item types that are subclass of [`osdi:Currency`]({{ config.extra.osdi }}#Currency). With this information, the applications that use the knowledge stored in an ontological repository may automatically update and/or convert costs. 

**Utility** ([`osdi:Utility`]({{ config.extra.osdi }}#Utility)) models health-related quality of life (QoL) measures (QALYs). If it represents a decrement in QoL, the [`osdi:isDisutility`]({{ config.extra.osdi }}#isDisutility) property is set to `true`; `false` otherwise. A utility u (`false`) is equivalent to a disutility of (base utility of the population - u).

Both costs and utilities can be defined to be used just once ([`osdi:appliesOneTime`]({{ config.extra.osdi }}#appliesOneTime) is set to `true`), or annually ([`osdi:appliesOneTime`]({{ config.extra.osdi }}#appliesOneTime) is set to `false`). A one-time utility is a loss of QALYs (a negative loss is a gain), added when a manifestation appears or when a strategy or one of its outcomes is applied. The costs and utilities of an acute manifestation apply per episode, so they must be one-time.

For example, the unit cost for the screening test is 0.89 euros of 2013 (1.23 US dollars in table 2 of the reference study).

**TTL Example (Unit Cost):**

```turtle
osdi:BD_Cost_ScreeningTest
    a owl:NamedIndividual , osdi:DeterministicParameter , osdi:Cost ;
    rdfs:label "Unit cost per BD screening test"@en ;
    osdi:hasDescription "Unit cost per BD screening test: reagent, equipment and staff time, expressed in 2013 euros" ;
    osdi:hasDataItemType osdi:Currency_Euro ;
    osdi:hasExpectedValue "0.8928"^^xsd:double ; 
    osdi:hasYear "2013"^^xsd:short ;
    osdi:appliesOneTime "true"^^xsd:boolean .
```

The disutility of a mild seizure disorder is applied annually as a decrement of the base utility of the individual. Annual payoffs only make sense for chronic progressions, such as a chronic seizure disorder: the payoffs of an acute seizure episode would be one-time.

**TTL Example (Disutility for Seizures):**

```turtle
osdi:BD_Disutility_MildSeizureDisorder
    a owl:NamedIndividual , osdi:DeterministicParameter , osdi:Utility ;
    rdfs:label "Disutility of seizures"@en ;
    osdi:hasDescription "Utility decrement for mild seizure disorder" ;
    osdi:hasDataItemType osdi:DI_EQ5D_Utility ;
    osdi:hasExpectedValue "0.040"^^xsd:double ; 
    osdi:isDisutility "true"^^xsd:boolean ; # This is a QALY decrement (disutility)
    osdi:appliesOneTime "false"^^xsd:boolean .
```

### 4.4. Calculated Parameters

Correctly modeling the correlation among parameters is a key aspect to consider, especially when dealing with sensitivity analyses. Hence, you should explicitly state such correlations instead of using the final values of the parameters as much as you can. **Calculated Parameters** ([`osdi:CalculatedParameter`]({{ config.extra.osdi }}#CalculatedParameter)) model values derived from an explicit formula involving other parameters. The formula can be expressed in different languages (currently, Excel [`osdi:Exp_Excel`]({{ config.extra.osdi }}#Exp_Excel), Java [`osdi:Exp_Java`]({{ config.extra.osdi }}#Exp_Java), Javaluator [`osdi:Exp_Javaluator`]({{ config.extra.osdi }}#Exp_Javaluator) and Java Expression Language [`osdi:Exp_JEXL`]({{ config.extra.osdi }}#Exp_JEXL) are supported by the applications using **OSDi**). The string representing the formula literal ([`osdi:hasExpressionValue`]({{ config.extra.osdi }}#hasExpressionValue)) should use the names of the individuals defined in OSDi, which at the same time, should be linked to the formula by means of the [`osdi:dependsOn`]({{ config.extra.osdi }}#dependsOn) property.

The example illustrates an annual cost calculation for the treatment and follow-up of a profound case: 10 mg of biotin per day (two 5-mg tablets, i.e., 730 tablets per year) and an annual evaluation (a specialist visit, an audiometry and a visual acuity test). The [strategies and resource usage section](resource_usage.md) shows how to derive such costs from the use of resources instead.

**TTL Example (Annual Cost Calculation):**

```turtle
osdi:BD_Cost_TreatedBD_NoComplications
    a owl:NamedIndividual , osdi:CalculatedParameter , osdi:Cost ;
    rdfs:label "Annual cost of treated BD patient without complications"@en ;
    osdi:hasDataItemType osdi:Currency_Euro ;
    osdi:hasYear "2013"^^xsd:short ;
    osdi:appliesOneTime "false"^^xsd:boolean ;
    osdi:hasExpressionValue "BD_BiotinTabletCost*2*365 + BD_SpecialistVisitCost + BD_AudiometryCost + BD_VisualAcuityTestCost"^^xsd:string ;
    osdi:dependsOn osdi:BD_BiotinTabletCost , osdi:BD_SpecialistVisitCost , osdi:BD_AudiometryCost , osdi:BD_VisualAcuityTestCost ;
    osdi:hasExpressionLanguage osdi:Exp_Excel .
```

### 4.5. Time reference of risks

The same number may mean very different risks: 0.1 may be a probability over one year, over ten years, or over the whole life of the individual. Hence, the data item type of a risk parameter must declare what it measures:

| Data item type | Meaning as a risk |
| --- | --- |
| [`osdi:DI_Probability`]({{ config.extra.osdi }}#DI_Probability) with [`osdi:hasReferencePeriod`]({{ config.extra.osdi }}#hasReferencePeriod) | Probability over the period, in years (e.g., 10 for a 10-year risk of myocardial infarction). The period is a parameter, so it may have its own uncertainty |
| [`osdi:DI_LifetimeProbability`]({{ config.extra.osdi }}#DI_LifetimeProbability) | Probability that the event happens at some moment, within its context and its age window ([`osdi:hasOnsetAge`]({{ config.extra.osdi }}#hasOnsetAge), [`osdi:hasEndAge`]({{ config.extra.osdi }}#hasEndAge)), e.g., the penetrance of a genetic variant. As a risk, [`osdi:DI_Proportion`]({{ config.extra.osdi }}#DI_Proportion) is equivalent |
| [`osdi:DI_Rate`]({{ config.extra.osdi }}#DI_Rate) | Number of events per person and year (e.g., 12 cases per 1000 person-years is 0.012). An incidence rate is declared with this type |
| [`osdi:DI_Incidence`]({{ config.extra.osdi }}#DI_Incidence) with [`osdi:hasReferencePeriod`]({{ config.extra.osdi }}#hasReferencePeriod) | Cumulative incidence: the probability over that period |
| [`osdi:DI_TimeToEvent`]({{ config.extra.osdi }}#DI_TimeToEvent) | Time until the event happens |
| [`osdi:DI_Probability`]({{ config.extra.osdi }}#DI_Probability) without a period | Probability per triggering event, when the context of the risk is an event (a pathway triggered by an event, see [`osdi:isTriggeredBy`]({{ config.extra.osdi }}#isTriggeredBy); an adverse event; or a strategy outcome). Otherwise, its time reference is not declared |

Relative parameters (relative risks, hazard ratios, odds ratios or factors) that modify a base risk are declared with [`osdi:hasRiskModifier`]({{ config.extra.osdi }}#hasRiskModifier) (see the [pathways section](pathway.md)).
