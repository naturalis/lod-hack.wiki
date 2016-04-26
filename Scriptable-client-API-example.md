One of the reasons why we open up data resources and try to integrate them is that individual researchers with some scripting skill might then be able to collect data at scale - i.e. not by pointing and clicking - to do interesting research with. (Other reasons of course include the possibility of developing value-adding tools and services on top of data resources.) 

To make this possible without researchers having to deal with the intricacies of individual service APIs and data representation formats, programming toolkits used by researchers - e.g. R packages or Bio* libraries - should provide the functionality to be able to instantiate service clients and run operations on them easily. In turn, this functionality can be provided more easily by toolkit developers if there is some uniformity in how web service APIs (are supposed to) behave.

[PhyloWS](https://evoinfo.nescent.org/PhyloWS) is the name for a loosely defined design pattern for querying and accessing web services that provide phylogenetic/systematic/taxonomic web data. The general idea is that a common understanding of this pattern should make it easier to design and develop clients with a uniform interface across services. The pattern is as follows:

- services are understood to have different contexts (or projections), such as 'taxon', 'specimen', 'tree', 'matrix', etc.
- queries can be called on URLs within each of these contexts. Queries might be [CQL](https://www.loc.gov/standards/sru/cql/spec.html) or just CGI query strings. SPARQL is considered out of scope (but very cool).
- a query returns a result set. Each result is globally uniquely identifiable by URI.
- a result set can be represented as a feed, e.g. as RSS/RDF.
- each result can be dereferenced by its URI and serialized in different ways.

This pattern has been implemented on [TreeBASE](http://treebase.org), on the [NeXML](http://nexml.org) website, and there are adaptors that implement the pattern for [TimeTree](http://timetree.org), [uBio](http://ubio.org) and [ToLWeb](http://tolweb.org). 

Client code for the PhyloWS pattern is available for the [Bio::Phylo](http://dx.doi.org/10.1186/1471-2105-12-63) libraries. At the hackathon, Rutger added an adaptor for the [NBA TaxonSearch](http://docs.biodiversitydata.nl/en/latest/api_taxonomic_data_services.html#taxon-search), whose functionality is demonstrated in a simple [example script](https://github.com/naturalis/lod-hack/blob/master/script/taxonSearch.pl). In addition, Rutger added a similar adaptor for NHM's CKAN interface is in development, demonstrated by [another example script](https://github.com/naturalis/lod-hack/blob/master/script/packageSearch.pl).

The notion that result sets under this pattern can be seen as "feeds" is demonstrated by the fact that query results can be serialized to RSS/RDF. For example, [a query for "Pongo pygmaeus" on the NHM package search service](https://rawgit.com/naturalis/lod-hack/master/script/packageSearch.rdf) renders as a feed in web browsers that recognize the RSS/RDF content type, i.e. FireFox.

The end game here is that multiple services from different institutions have scriptable access through the same client side interface (as can be seen in the example script) so that relatively tech-savvy researchers can productively collect data across providers.



