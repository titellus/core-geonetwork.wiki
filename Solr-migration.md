# On going work:


* Selection / Client side / Add q parameter to select the records matching a specific query. Not related to seesion last search anymore. See SelectionManager
* OAIPMH / Add Solr support in Lib. Needs query to tests.
* DateTime
 * Index / Add timezone. Value in index is in UTC. https://github.com/geonetwork/core-geonetwork/blob/develop/domain/src/main/java/org/fao/geonet/domain/ISODate.java
* Log search / Keep or drop ?
* What to do when Solr is down ? Client side alert
* Multilingual indexing
* Cleaning
 * Client / Drop all ```@json```
 * Field constants - Move all Solr fields in one class https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneIndexField.java and https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/constants/Geonet.java#L624
* CSW / GetDomain / RangeValues
* CSW / Config / Mapping to solr field

## Future improvements

* Client side: move away from Wro4j to Brunch ?