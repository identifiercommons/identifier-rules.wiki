# Rule 7: Implement a version-management policy

Changes in data resources impact how they can be referenced and used. If you issue identifiers, document the change history for the resource (see also Rule 8), or version the identifier itself, or do both and document these. 

Explicit versioning is recommended if prevailing use of an unversioned identifier results in “breaking changes” (e.g., a change in the hypothesized cause of a disease). However, if new information about the entity emerges slowly and the changes are “non-breaking”, it is reasonable to instead maintain a machine-actionable change history wherein the changes are also categorized. Versioning and change history work well together, especially when multiple types of changes overlap. Even when previous records are removed, the URI should continue to resolve, but to a “tombstone” page ([Rule 8](8-Do-not-re-assign-or-delete-identifiers)). 

A summary of versioning recommendations follows in Tables 2a and 2b below. The article [Data publication consensus and controversies](http://dx.doi.org/10.12688/f1000research.3979.3) gives a more in-depth discussion of change management considerations. 

If you version identifiers at the level of the individual record, you must version in the LRI after the dot per UniProt in Table 2a; this provides continuity in your site and also enables a single CURIE prefix to be used with any version: UniProt:P12345.3  http://www.uniprot.org/uniprot/P12345.3.