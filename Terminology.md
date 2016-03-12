An **identifier** is a sequence of characters that identifies an entity. 

**Permalink URI**: https://w3id.org/id-rules/terminology

**Local Resource Identifier** (LRI) is an identifier that is unique within the scope of a single database. 
* Databases and library systems often refer to the LRI as an _Accession Number_.
* LRI formats vary by provider and may have subparts; however subparts are non-uniform and therefore not described here. For example, a LRI may be opaque (e.g. `A0A022YWF9`) or recognizable (e.g. `ZDB-GENE-980526-388`)

**Global identifier** is an identifier that is guaranteed to be globally unique:
* **Uniform Resource Identifier** (URI) is an identifier that is uniform; it is an ASCII string that uniquely identifies a resource. In this paper, by URI we mean only those URIs of type HTTP, HTTPS, FTP, etc. that actually resolve to (provide or redirect to) a webpage containing information about the identified entity. An example of a URI is http://zfin.org/ZDB-GENE-980526-388. 
* When referring to compact URIs (**CURIES**), we mean an identifier comprised of `<Prefix>:<LRI>` wherein prefix is deterministically expandable to a resolving namespace (see below) which alone is the basis for the CURIE’s global uniqueness. An example of a CURIE is `ZFIN:ZDB-GENE-980526-388`
* A **resolving namespace** is a se­quence of characters which, when prepended to the LRI, yields the URI. In the ZFIN example above, the prefix is ZFIN and the resolving namespace is http://zfin.org/

See also [Examples of provisioning resolvable URIs](Examples-of-provisioning-resolvable-URIs) and glossary (Table S2) for additional terms and concepts.