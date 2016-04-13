# On going work:

* Search 
- [ ] Parameters / No default set. Client needs to define all (before, search defaults on isTemplate:n)
- [ ] Server / Response / After search, some extra info must be added to the Document (eg. geonet:info/edit indicate if the document can be edited). See buildPrivilegesMetadataInfo in https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneSearcher.java#L367
- [ ] Client / SolrRequestManager should use /features or /records depending on the type of resources to query see https://github.com/titellus/core-geonetwork/blob/solr/solr/solr-bridge/src/main/java/org/fao/geonet/solr/SolrHTTPProxy.java#L88
- [ ] Client / Can not sort on multivalue field (eg. denominator)


* Indexing
- [ ] Server / Add method to increase popularity, rating (one field in the doc without reindexing the full doc)

* Selection 
- [ ] Client side / Add q parameter to select the records matching a specific query. Not related to seesion last search anymore. See SelectionManager

* Relation 
- [ ] Editor / Update field name in relation panel


* OAIPMH
- [ ] Add Solr support in Lib. Needs query to tests.

* DateTime
- [ ] Index / Add timezone. Value in index is in UTC. https://github.com/geonetwork/core-geonetwork/blob/develop/domain/src/main/java/org/fao/geonet/domain/ISODate.java

* Log search / Keep or drop ? Maybe analyze Solr log instead - all requests made using GET contains parameters.

* What to do when Solr is down ? Client side alert. Error on startup if Solr down

* Multilingual indexing

* CSW 
- [ ] GetDomain / RangeValues is now unsupported (not that important)
- [ ] Config / Review mapping to solr field

## Cleaning

- [ ] Remove Lucene* (ie. deps, index, config)
- [ ] Field constants - Move all Solr fields in one class in a module that all other modules can access https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneIndexField.java and https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/constants/Geonet.java#L624
- [ ] Client / Drop all ```@json``` and drop this mode in favour of _content_type

## Experiments

* Highlighting (https://cwiki.apache.org/confluence/display/solr/Standard+Highlighter)

eg. http://localhost:8984/solr/catalog_srv_shard1_replica1/select?q=map&rows=1&wt=json&indent=true&hl=true&hl.fl=resource*&hl.simple.pre=%3Cstrong%3E&hl.simple.post=%3C%2Fstrong%3E

Response contains:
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


## Future improvements

* Client side: move away from Wro4j to Brunch ?