First discussion on this WP toke place via email between leader of this WP and chair of the GML SWG (Clemens Portele).

There are two work items that have a place in this work package, the first of which has the highest priority : 
1. Address & solve CR #232, ‘gml:id attribute on LinearRing’ which is preventing CityGML to use GML 3.2 or higher instead of GML 3.1.1. https://portal.opengeospatial.org/files/?artifact_id=50396
1. Find and describe a way to “allow CityGML 3.0 to update to future versions of GML after version 3.0 is released without breaking backwards compatibility” as per the description of this WP. 

## The LinearRing CR
This one I definitely want to solve (i.e. deliverable: a new/bugfix release of GML), which means we have to get the GML SWG into action. Any thoughts on that? The CR in question has already been discussed in 2012 at the Seoul meeting (see https://portal.opengeospatial.org/wiki/GML3x3swg/Meeting20121011) and before that on the GML-SWG mailing list (December 2011). 
 
After the Seoul meeting things did not progress any further. The next steps would be to write up the issue & arguments, discuss this with the GML SWG (via email/telecon) and have an e-vote. 

A GML SWG meeting was held in Calgary (Tuesday) to address this CR and other CRs. Results of the meeting are not yet known. The intention is to create a corrigendum for GML 3.2.1.

## Decoupling CityGML from GML versions
This one is more a nice-to-have. Deliverable is either a description of a solution we agree is feasible, or a description of the arguments why there is no feasible solution. 
 
If CityGML 3.0 separates the conceptual model from the GML encoding (as is the goal of work package 4: https://github.com/opengeospatial/CityGML-3.0/wiki/WP%2004%20Home) , then the conceptual model is also separated from a specific GML version. However, any specific encoding of CityGML in GML (i.e. a CityGML GML Application Schema), would always use a specific GML version. How else could software implement this CityGML GML encoding? When a standard depends on another standard and this other standard changes in a non-backwards compatible way, then your standard is going to be affected. Of course you could create more than one GML encoding, one for each supported GML version. However this is extra hassle for implementations who would be expected to support them all and CityGML datasets that could become incompatible because they use different GML encodings, etc.

As pointed out by the GML SWG chair, a new version of GML that is not backwards compatible with the current version is not expected (except for potential bugfixes that are necessary and even then considering backwards compatibility is very important). And in the unlikely case that at some point OGC decides to publish a new version of GML that is not backwards compatible, it is not clear how to “allow CityGML 3.0 to update to future versions of GML after version 3.0 is released without breaking backwards compatibility” as noone knows how that version of GML would differ from GML 3.2+.

Filter Encoding decoupled from specific GML versions by using <any> instead of GML geometry elements, but this does not work in application schemas as you will always use the GML base types and elements.

