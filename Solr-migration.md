# On going work:

* Search results
 * After search, some extra info must be added to the Document (eg. geonet:info/edit indicate if the document can be edited). See buildPrivilegesMetadataInfo in https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneSearcher.java#L367

* Selection / Client side / Add q parameter to select the records matching a specific query. Not related to seesion last search anymore. See SelectionManager
* OAIPMH / Add Solr support in Lib. Needs query to tests.
* DateTime
 * Index / Add timezone. Value in index is in UTC. https://github.com/geonetwork/core-geonetwork/blob/develop/domain/src/main/java/org/fao/geonet/domain/ISODate.java
* Log search / Keep or drop ?
* What to do when Solr is down ? Client side alert
* Multilingual indexing
* CSW / GetDomain / RangeValues is now unsupported (not that important)
* CSW / Config / Review mapping to solr field

## Cleaning

* Remove Lucene* (ie. deps, index, config)
* Field constants - Move all Solr fields in one class in a module that all other modules can access https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneIndexField.java and https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/constants/Geonet.java#L624
* Client / Drop all ```@json``` and drop this mode in favour of _content_type

## Future improvements

* Client side: move away from Wro4j to Brunch ?