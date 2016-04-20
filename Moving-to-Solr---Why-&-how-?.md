
Since [quite some times](https://trac.osgeo.org/geonetwork/wiki/Bolsena2010), GeoNetwork community has been discussing the move from Lucene to Solr in order to improve user search experience. Main motivations for that move was:

* Improve suggestions (eg. spell check, suggest only on user records)
* Facets on any fields and cross fields facet hierarchy
* Scoring, boosting results
* Highlights in response
* Join query
* Improve Lucene memory issues on some setup (require restart)
* Reduce Lucene multilingual/search complexity

Moving from Lucene to Solr introduce a major change in the application. Solr is running aside GeoNetwork. A proxy is implemented in GeoNetwork to do search and enrich query and response based on user privileges.

Based on the [WFS data indexing](https://github.com/geonetwork/core-geonetwork/wiki/WFS-Filters-based-on-WFS-indexing-with-SOLR) funded by [Ifremer](http://sextant.ifremer.fr), a first codesprint was made in April 2016 with [titellus](http://titellus.net) (Francois Prunayre) and [camptocamp](http://camptocamp.com) (Patrick Valsecchi, Antoine Abt, Florent Gravin) to replace Lucene by [Solr](http://lucene.apache.org/solr/).

This codesprint focus on starting the move to Solr in order to identify main issues & risks / main benefits and draw a roadmap in order to then look for funding. This document sum-up what has been done so far and illustrate features that could be relevant for GeoNetwork.

# Codesprint main target

* Analyze how to move to Solr
* Investigate Solr features and illustrate the benefits
* Start migration focusing on main search service and CSW; identify features to deprecate
* Illustrate with a simple search interface providing the capability to search on metadata and datasets


# Technical overview


New dependency:

* Solr 6
* Java 8 required
* Removed Lucene 4.9 dependency

GeoNetwork major changes:

* Angular app use a simple HTTP Interceptor to allows basic search (the interceptor mimic q service query/response translation from/to Solr format)
* New experimental Angular UI for search (on features and metadata)
* Integrate cleaning PR ie. Remove ExtJS UI, Old XSL services, Z39.50 server 

Source code: https://github.com/titellus/core-geonetwork/tree/solr


# Preview of improvements

First experiments:

* Geographic features https://www.youtube.com/watch?v=VFiQEi0U-yc (indexing, attribute table view, facetting, heatmaps)
* (Meta)data search https://www.youtube.com/watch?v=3FyugQMxaiE


## Fine tuned queries

[Query syntax](https://cwiki.apache.org/confluence/display/solr/The+Standard+Query+Parser) could be used to make more flexible searches:

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWNDhuSS04YlVYN2s)


Search and index analysis chain is also better configured and will avoid search errors like when [searching on full title](https://github.com/geonetwork/core-geonetwork/issues/1003).

## Spellcheck & suggestion

[Spell checking module](https://cwiki.apache.org/confluence/display/solr/Spell+Checking) allows to suggest related search to end users in case of typo. [Suggestion module](https://cwiki.apache.org/confluence/display/solr/Suggester) can be used to provide suggestions based on field in the index.

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWNm9FZGNUSzZrazg)

Spell check also works on phrase

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWTWpvV1NncUNCRUU)


Suggestion is based on a search and could not provide terms that are not matching results as current implemtation does (see https://github.com/geonetwork/core-geonetwork/issues/1466, https://github.com/geonetwork/core-geonetwork/issues/634, https://github.com/geonetwork/core-geonetwork/issues/1003.

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWb2p3VFZxSWNzOVE)


### Configuration

Sample query [http://localhost:8984/solr/catalog_srv_shard1_replica1/spell?q=bosin&spellcheck=true&spellcheck.collateParam.q.op=AND](http://localhost:8984/solr/catalog_srv_shard1_replica1/spell?q=bosin&spellcheck=true&spellcheck.collateParam.q.op=AND)

Spellcheck and suggestion configuration is made in:
* solrconfig.xml: define module configuration
* schema: define which fields use to build the dictionary (currently, title, tags, abstract)


Response contains a dedicated ```spellcheck``` and ```suggestion``` section:
```
<response>
<result name="response" numFound="0" start="0"/>
<lst name="spellcheck">
 <lst name="suggestions">
  <lst name="bosin">
  <int name="numFound">1</int>
  <int name="startOffset">0</int>
  <int name="endOffset">5</int>
  <int name="origFreq">0</int>
  <arr name="suggestion">
   <lst>
    <str name="word">basins</str>
    <int name="freq">1</int>
   </lst>
  </arr>
 </lst>
</lst>
<bool name="correctlySpelled">false</bool>
<lst name="collations">
 <lst name="collation">
  <str name="collationQuery">basins</str>
  <int name="hits">1</int>
  <lst name="misspellingsAndCorrections">
  <str name="bosin">basins</str>
```

### More work required

* Configure the dictionary updates (on commit ?)
* Add from the admin the capability to rebuild the dictionary
 * "Also don't forget to build the spellcheck dictionary before you use it:"
 * URL to trigger dictionnary update http://localhost:8984/solr/catalog_srv_shard1_replica1/select?&suggest=true&suggest.dictionary=mainSuggester&suggest.buildAll=true


## Highlighting

The [Highlighter module](https://cwiki.apache.org/confluence/display/solr/Standard+Highlighter) provides the capability to highlight matching words in results eg. in abstract.


![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWa1g5QW5LZUczaEE)


* Sample query: http://localhost:8984/solr/catalog_srv_shard1_replica1/select?q=map&rows=1&wt=json&indent=true&hl=true&hl.fl=resource*&hl.simple.pre=%3Cstrong%3E&hl.simple.post=%3C%2Fstrong%3E
* Sample response:
```
document....
},
  highlighting: {
    501: {
      resourceAbstract: [
        "Use this template to describe a static <strong>map</strong> (eg. PDF or image) or an interactive <strong>map</strong> (eg. WMC)."
      ]
    }
  }
```

Note: Field MUST be tokenized. eg. does not work with String, should use text_general type.


## Facetting

Instead of using the server config-summary.xml which defines a predefined list of facets, Solr allows to create facet on any fields. The client could easily request any facets required. For example, the WFS feature data filter computes automatically facets on all feature attributes. It computes statistics on field for numeric and date type fields and compute facet configuration on-the-fly:

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWRjJUeUZXeHBUemc)


GeoNetwork facet only support term facet returning a list of values with a count of records. More advanced [facetting could be done with Solr](https://cwiki.apache.org/confluence/display/solr/Faceting):
* range
* interval
* heatmap (for geometry)
* pivot

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWTFlLZWtiQ0h5bzA)


Pivot can also be quite flexible using the new [Solr facet API](http://yonik.com/json-facet-api/) allowing multilevel facets. User could for example request:
* a first level facet on resource type (eg. feature/dataset/service)
* a second level facet on point of contact
* a third level on conformity
* ... and get statistics on each pivot

eg. http://localhost:8984/solr/catalog_srv_shard1_replica1/select?indent=on&q=*:*&wt=json&rows=0&facet=true&json.facet={test:{terms:resourceType}}


eg. http://localhost:8984/solr/catalog_srv_shard1_replica1/select?indent=on&q=*:*&wt=json&rows=0&facet=true&json.facet={level1:{type:terms,field:resourceType,missing:true,facet:{tag:{type:terms,field:tag}}}}


Facet API also provide the capability to request more facet values, paging in facets, ...



## Grouping/Collapsing

Those features could be relevant to grouping results (datasets/serie, features/dataset, ...). Links between document must be added in the index. eg. search can be combined on both metadata and features.

* Sample query: 
 * http://localhost:8984/solr/catalog_srv/select?indent=on&q=+docType:feature&wt=json&group=true&group.field=parent&group.limit=4
 * Get metadata with feature http://localhost:8984/solr/catalog_srv/select?indent=on&q={!join%20from=parent%20to=metadataIdentifier}+%2BdocType:feature&wt=json&fl=resourceTitle
 * Get metadata with feature about "MEDECO" http://localhost:8984/solr/catalog_srv/select?indent=on&q={!join%20from=parent%20to=metadataIdentifier}+%2BdocType:feature+%2BMEDECO&wt=json&fl=resourceTitle



```
grouped: {
 parent: {
  matches: 8624,
  groups: [
  {
   groupValue: "89dee307e38c972b333b152d9bd19bb2e9bb0d4d",
   doclist: {
   numFound: 49,
   start: 0,
   docs: [
   {
     id: "states.1",
     docType: "feature"
```

More work required: 
* groupValue contains the UUID (how to get label ?)
* Issue on group on multivalue field
* Block join (https://cwiki.apache.org/confluence/display/solr/Other+Parsers)

Issues:
* Does not return info about child docs.

## Spatial searches

Spatial search has been tested for both feature and metadata indexing/searching. Indexing of millions of object was tested. Some limitations were identified and need some more testing (eg. indexing ship track over the world was quite long to index based on the index grid size).


Heatmap feature is also used in feature analysis.


Spatial searches is based on Lucene spatial and does not use GeoTools filter. So far, spatial queries looks to be working fine.


## Performances

To be tested.

## Misc.

Also some functionalities like synonyms were not tested in that context but can be useful to improve search.


# Client search application

The simple search application focused on drafting Angular components to easily create interface on top of Solr Search. In that work, we tried to overcome issues made in the first Angular components (eg. difficulties to have more than one search in the same app) and we started the design of components for search (eg. requestHandler, facets, results, paging, ...).

TODO: Add some more details.



# Preview of limitations




# Solr migration

## Solr proxy

* DONE / Spell checker is available at URL http://localhost:8080/geonetwork/srv/api/0.1/search/records/spell?q=urban%20atlas%20%2Bitaly&wt=json&row=0 and could probably be combined with /search/records in solconfig.xml
* DONE / Add a search on all type of resources (metadata and features): maybe we should have /search (to search on all) and /search/records to limit to metadata ? The /search should add a ```-(-docType:metadata AND (+docType:metadata +_op0:1))``` for privileges ?
* gzip between Solr and proxy


## Search

* DONE / Server / Response / After search, some extra info must be added to the Document (eg. geonet:info/edit indicate if the document can be edited, selected). See buildPrivilegesMetadataInfo in https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneSearcher.java#L367
* DONE / Client / SolrRequestManager should use /features or /records depending on the type of resources to query see https://github.com/titellus/core-geonetwork/blob/solr/solr/solr-bridge/src/main/java/org/fao/geonet/solr/SolrHTTPProxy.java#L88
* DONE / What to do when Solr is down ? Client side alert. Error on startup if Solr down

![draft](https://drive.google.com/uc?export=download&id=0BwyvNKYgG4ZWWjliaVZnMUhzM0E)

* RSS/CSV search
* Parameters / No default set. Client needs to define all (before, search defaults on isTemplate:n)
 * Deprecate SelectionManager.updateMDResult
* Server / Response / Can we have complex JSON object in response instead of only flat structure ?
* Client / Can not sort on multivalue field (eg. denominator): Create min and max field in index




## Indexing

* DONE / Server / Add method to increase popularity, rating (one field in the doc without reindexing the full doc) See Atomic updates https://cwiki.apache.org/confluence/display/solr/Updating+Parts+of+Documents
* DONE / rating query http://localhost:8080/geonetwork/srv/eng/md.rate?_content_type=json&uuid=78f93047-74f8-4419-ac3d-fc62e4b0477b&rating=5


* Deprecate SearchManager


## Tests

* How to setup/start Solr for running tests ?

## WFS Indexing

* DONE / geom indexing broken

## Selection 

* Client side / Add q parameter to select the records matching a specific query. Not related to session last search anymore. See SelectionManager

## Relation 

* Editor / Update field name in relation panel


## Search services


### ATOM

TODO

### OAIPMH
* Add Solr support in Lib. Needs query to tests.

### CSW

* GetDomain / RangeValues is now unsupported (not that important)
* DONE / GetRecords
* Virtual CSW
* Config / Review mapping to solr field


## API Changes

* GetPublicMetadataAsRdf : Move from URL params to Solr query eg. /rdf.metadata.public.get?q=...
* Log search / Removed: Analyze Solr log instead - all requests made using GET contains parameters.
* Admin console / Dashboard : Removed - Use Solr facets instead.
* Search / No support of geom by id geometry:region:kantone:15
* CSW
 * Language is defined by URL only to return DC response (no language detection).
 * GetRecords / Result_with_summary custom extension is removed
 * GetDomain / no support for range

## Misc

* DateTime
 * Index / Add timezone. Value in index is in UTC. https://github.com/geonetwork/core-geonetwork/blob/develop/domain/src/main/java/org/fao/geonet/domain/ISODate.java
* Multilingual indexing
* Multinode mode


## Cleaning

* Merge cleaning PR in Solr branch ? https://github.com/geonetwork/core-geonetwork/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+cleaning to make Lucene removal easier.
* Remove Lucene* (ie. deps, index, config)
* Field constants - Move all Solr fields in one class in a module that all other modules can access https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneIndexField.java and https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/constants/Geonet.java#L624
* Client / Drop all ```@json``` and drop this mode in favour of _content_type


## Future improvements

* Client side: move away from Wro4j to Brunch ?