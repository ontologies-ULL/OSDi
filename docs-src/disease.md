We will start by describing how to represent a disease and its progression using **OSDi**. We will just define the elements but not the parameters that characterize the progression and risks.

### 3.1. Defining the Disease

![Disease classes](img/osdi_disease.png)

The **Disease** ([`osdi:Disease`]({{ config.extra.osdi }}#Disease)) class is specialized using subtypes like ([`osdi:InheritedDisease`]({{ config.extra.osdi }}#InheritedDisease)) or ([`osdi:RareDisease`]({{ config.extra.osdi }}#RareDisease)). The automated generation of models is expected to use this information in the future to infer the best model paradigm and structure based on this and other characteristics. 

BD is modeled as an inherited and rare disease using ([`osdi:InheritedDisease`]({{ config.extra.osdi }}#InheritedDisease)) and ([`osdi:RareDisease`]({{ config.extra.osdi }}#RareDisease)). 

**TTL Example:**

```turtle
osdi:BD_Disease
    a osdi:InheritedDisease ,
      osdi:RareDisease ;
    rdfs:label "Biotinidase deficiency"@en ,
               "Deficiencia de biotinidasa"@es ;
    osdi:hasDescription "Inherited metabolic disorder caused by deficiency of the biotinidase enzyme. The decision model distinguishes profound and partial biotinidase deficiency, each with its own untreated reference development."@en .
```

A disease may also declare its own transitions to death ([`osdi:hasDeathTransition`]({{ config.extra.osdi }}#hasDeathTransition)), i.e., a disease-specific mortality that competes with the background mortality of the population (see the [pathways section](pathway.md#transitions-to-death-and-exit-transitions)).
