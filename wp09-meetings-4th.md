Minutes of telecon WP09 12 January 2015

Agenda: 
- Discuss semantic construction parts based on examples (to be provided by Heinrich)
- Codelists

Present: 
- Linda
- Heinrich
- Joachim
- Gerhard
- Volker

UML model
Before starting with the discussion on construction parts, the UML model as shown by Dimitri was briefly discussed. There was some question whether there were any changes needed to the model. We confirmed that those present in the telecon agree this is still the current model. Specifically: 


=== under construction === 

Construction parts discussion. 
Analog to building part modeling. 
Motivation from legislation. Parts are relevant, and mentioned, in german legislation. Installation parts are mentioned in european environmental legislation. Legislation processes are a citygml use case. 
‘part’= part of the whole construction
‘installation’= not structural, but technical part of construction. 
Argument con, Joachim, Gerhard:
OtherConstruction is a generic thing, making it difficult to define its parts. It would have to be defined for each variety of OtherConstruction. We need to be precise. 
Conclusion: parts & installations NOT in this version but postponed to later version, when more specific construction classes would be added. I.e. there would be no class OtherConstructionPart in future, but there could be a WindmillPart. 
Back to UML model. According to Heinrich the minutes say the SWG said it should be simplified somewhat. But he interpreted this wrong. 
Cityfurniture in OtherConstructions module, is that ok? Yes no objections. 
Gerhard points out OtherCOnstruction
Has a dynamic definition, depending on other classes. This is true but also for eg. Genericcityobject. It is stable in the context of one version of citygml. 
Does not like the name. But has no alternative. 
Codelists
The CityGML 2.0 codelists are based on ALKIS. 
Proposed to have a codelist discussion in Barcelona. The others agreed. Descibe the consequences (impact on codelists of all parts of the standard – need for a codelists workpackage oid)
Question 1: normative or informative?
Question 2: hierarchic or flat?
Question 3: Extensible & if yes how? Only at leafs or also at higher branches?
Before knowing the answer to these questions we can already work on the contents of the OtherConstruction codelists (at least the most detailed level). 
Next telecon
2 february 10 – 11 AM
OR if Dimitri can’t, 4 february 10-11 AM. Action confirm date with him.
Gerhard, Heinrich, Joachim to provide English translation from relevant ALKIS feature types. Next meeting discuss this, compare to what we have. 
