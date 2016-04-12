* Issues:
 * Selection / Client side / Add q parameter to select the records matching a specific query. Not related to seesion last search anymore. See SelectionManager
 * OAIPMH / Add Solr support in Lib. Needs query to tests.
 * DateTime
  * Index / Add timezone. Value in index is in UTC.
  * https://github.com/geonetwork/core-geonetwork/blob/develop/domain/src/main/java/org/fao/geonet/domain/ISODate.java
* Log search
* What to do when Solr down ?
* Multilingual indexing
* Cleaning
 * Client / Drop all ```@json```
 * Field constants https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/kernel/search/LuceneIndexField.java and https://github.com/geonetwork/core-geonetwork/blob/develop/core/src/main/java/org/fao/geonet/constants/Geonet.java#L624


## Improvements

* Client side: move away from Wro4j to Brunch ?