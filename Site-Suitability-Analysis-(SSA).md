Site Suitability Analysis (SSA)([Itani et al., 2022](https://linkinghub.elsevier.com/retrieve/pii/S0301479722017352)) is often employed to map suitability for Managed Aquifer Recharge (MAR)-- what Dillon ([2005](http://link.springer.com/10.1007/s10040-004-0413-6)) describes as the purposeful recharge of water to targeted confined or unconfined aquifers for further use or environmental benefit, or in identifying Groundwater Potential Zones (GPZs), sometimes referred to as Groundwater potential sites (GWPS)([Suliman et al., 2022](https://www.gaee.agh.edu.pl/gaee/article/view/207)).


> "The selection of a suitable recharge site is another critical step in the design stage of a MAR project, as the site influences the selection of an appropriate recharge technique" [Sallwey et al., 2019](10.1139/er-2018-0069) _cites_ [Dillon 2005](10.1007/S10040-004-0413-6) [Rahman et al., 2012](https://linkinghub.elsevier.com/retrieve/pii/S0301479712000047) [Russo et al., 2015](https://ngwa.onlinelibrary.wiley.com/doi/10.1111/gwat.12213)


> "Site suitability for MAR is often based on intrinsic factors like hydrogeology, topography, soil type, land-use, and climate as these factors control the groundwater recharge process." [Sallwey et al., 2019](10.1139/er-2018-0069)


> "There are no guidelines or a common understanding on how suitability mapping should be conducted, and there is considerable variability as to what factors are assessed and how they are weighted" [Sallwey et al., 2019](10.1139/er-2018-0069)

> "Even among experts, the relative importance of a criterion is highly debatable" [Sallwey et al., 2019](10.1139/er-2018-0069) _cites_ [Chowdhurry et al., 2010](http://link.springer.com/10.1007/s12665-009-0110-9)




_Compare and contrast MAR with more Incidental recharge analyses like GPZ and GWPS_ (Ryan to add)

Multi-criteria decision analysis with GIS, often referred to as GIS-MCDA (Malczewski 1999;Fathi et al., 2021), MCDA (Baghel et al., 2023; Itani et al., 2022), or MCDM (Raja Shekar and Mathew, 2023; Souei and Zouaghi 2021) is a methodology to evaluate alternative solutions to a problem given a specific goal(Malczewski 1999;Fathi et al., 2021). Fathi and others (2021) outline the following five steps to this process for GIS-MCDA for MAR suitability:

1. Problem Statement

> **define objectives** _"The problem definition refers to identifying and formulating the proper decision problem analysis. This may include information on the purpose of MAR implementation and contingencies, such as source water and proposed MAR techniques. A clear understanding of the decision problem leads to the formulation of one or more MAR objectives."_ 

2. Screening of Suitable Areas

> **rough screening** _"screening to exclude parts of the case study that are unsuitable for implementing the relevant MAR technique. The reasons for non-suitability in an area can be polyvalent and are problem conditional; constraint criteria and threshold values must be specified accordingly. This rough screening is needed to remove strictly unsuitable areas by applying the Boolean logic before proceeding to Suitability mapping, where areas are graded from low to high suitability."_ 

3. Suitability Mapping
> _"Suitability mapping consists of assigning weights to the selected criteria and combining the weighted criteria by decision rules in GIS. The weights reflect the relative importance of each criterion."_ 

> i. criteria

> in Fathi and others' review of 30 GIS-MCDA MAR suitability papers:
> * more than half the studies applied some screening out using boolean logic often on one more criteria (LULC, soil, or geology)
> * Most of the studies (64%) used no more than seven criteria for suitability mapping with a dominant focus on physical land features and lithosphere characteristics.
> * Most of the studies (77%) include slope in the set of criteria. Note that a gentle slope enhances groundwater recharge by favoring infiltration, though this is most relevant in spreading methods. 

>> "The site suitability assessment for MAR can be acheived bby combining multi-criteria decision Analysis (MCDA) for solving spatial problems with geographical information systems (GIS). THe conjuctive use of tehse two distinct fields of science is known as GIS-MCDA" [Sallwey et al., 2019](10.1139/er-2018-0069) _cites_ [!Malczewski 2006](http://www.tandfonline.com/doi/abs/10.1080/13658810600661508)

Weighting methods define the relative importance of criteria, while decision rules apply those weights to evaluate and rank alternatives.

![](https://github.com/travisz09/ATUR-Broad-Suitability-Analysis/blob/main/images/Weigting_digram.svg)

# **Multi-criteria decision making (MCDM)**

MCDM is a process used to evlate and rank multiple alternatives based on several conflicting criteria. It helps decision-makers systematically analyze trade-offs to select the best option in complex decision scenarios.


## Weighting Methods

List of weighting methods from [Fathi et al., 2021](https://link.springer.com/10.1007/978-3-030-68124-1_2)

* Hybrid

Combines multiple methods, balanced weighting

* OWA - Ordered Weighting Average

Ordered weighting, Controls decision-making behavior (risk attitude) 

* Fuzzy Logic

Degree of membership. Handles uncertainty and vaugness, deals with imprecise and qualitative data.

* Boolean Logic

Binary logic (0 or 1). Implements hard constraints. Simple, strict filtering

* AHP - Analytic Hierarch Process

 
Pairwise comparison, Derives subjective weights systematically, ensures consistency in judgment


* WLC - Weighted Linear Combination 


Weighted Sum, Allows trade-offs among criteria, easy to implement and interpret

* WOE - Weight of Evidence

Bayesian Probability, evaluates evidence-based importance, incorporates historical data effectively.


## Decision Rules

List of decision rules from List of weighting methods from [Fathi et al., 2021](https://link.springer.com/10.1007/978-3-030-68124-1_2)


* Rating method
* Ranking method
* Pairwise comparison 
* Boolean logic
* Fuzzy Logic
* MIF
* Hybrid


4. Sensitivity Analysis

> **Assess robustness** _" Sensitivity analyses uncover the relative change sin the final MAR suitability map when changing criteria or weights. These relative changes can be displayed by changing one factor at a time or all factors simultenously, depending on whether inter-factor influences are considered important or not. Various approaches to sensitivity analysis are summarized by Malczewski (1999, p 260). Commonly applied techniques for sensitivity analysis include PCA (Principal component analysis (Andreo et al., 2008), scaling methods (Kattaa et al., 2010), re-assigation of criterion values (Fenta et al. 2015; Gdoura et al., 2015l Fathi et al., 2020), and ocmbination of contrasting suitability classes using an area of interest technique (Fuentes and Vervoort, 2020)."_ 
> For more information on sensitivity analyses _see (Malczewski 1999, Delgado and Sendra, 2004; Ligmann-Zielinska and Jankowski 2008; Feizizadeh et al., 2015)_

5. MAR Suitability Map




There are no common guidelines on how GIS-based Multi-criteria Decision Analysis (MCDA) should be conducted or what criteria to use [Sallwey et al., 2019](http://www.nrcresearchpress.com/doi/10.1139/er-2018-0069). However, Sallwey and others [2019](http://www.nrcresearchpress.com/doi/10.1139/er-2018-0069) created a database of 66 GIS-based MCDA studies mapping MAR suitability from 1996 - 2017. We used the [INOWAS database](https://www.inowas.com/tools/t04-database-for-gis-mcda/) to determine the most common criteria for MAR suitability mapping. Table 1 shows their database's most utilized criteria among all MAR studies. Table 2 shows the ten most common criteria used among studies without a specific type of MAR defined. 

**Table 1.** _Suitability criteria used in five or more studies among all MCDA MAR studies_ 
|     Criteria             |Frequency|
|--------------------------|---------|
|Slope                     |57       |   
|Land Use/Land Cover       |43       |
|Geology/Lithology         |32       |
|Soil type/Soil Texture    |30       |
|Drainage Density/intensity|25       |
|Geomorphology             |22       |
|Aquifer Thickness         |19       |
|Hydrological Soils        |17       |
|Groundwater Level         |16       |
|Lineament Density         |15       |
|Aquifer Transmissivity    |11       |
|Distance btw Supply/sink  |11       |
|Groundwater - Salinity    |10       |
|Rainfall                  |9        |
|Distance to Urban Areas   |8        |
|Distance to roads         |8        |
|Hydrogeology              |6        |
|Runoff Coefficient        |6        |
|Soil Depth                |5        |
|Water Table Fluctuation   |5        |
|Unsaturated Zone Thickness|5        |
|Elevation source to sink  |5        |
|Drainage order number     |5        |
|Aquifer permeability      |5        |
|Aquifer storage capacity  |5        |


**Table 2.** _Suitability criteria used in two or more studies among studies with non-specific MAR types (19 studies)_
|     Criteria             |Frequency|
|--------------------------|---------|
|Slope|14|
|Geology/lithology|14|
|Drainage density/intensity|13|
|Land Use Land Cover|13|
|Soil Type/texture|10|
|Lineament density|9|
|Geomorphology|8|
|Groundwater Level|5|
|Hydrological Soils|3|
|Soil Depth|3|
|Aquifer Permability|3|
|Aquifer Storage capacity|3|
|Rainfall|3|
|Drainage order number|2|
|Fractured outcrop|2|
|Distance btw supply & sink|2|
|Aquifer Transmissivity|2|

**Table 3.** three shows the top ten criteria used in a Review of 30 GIS-MCDA from a more recent study (Fathi et al., 2021)
|     Criteria             |Frequency|
|--------------------------|---------|
|Slope|23|
|Lithology|15|
|Drainage Density|14|
|Geology|13|
|LULC|11|
|Soil|11|
|Lineaments/faults|11|
|Geomorphology|9|
|Depth to Groundwater|9|
|Topography|8|


# Resources:

* [IGRAC - MAR Portal](https://ggis.un-igrac.org/view/marportal/)

* [INOWAS Tools](https://dss.inowas.com/tools) 