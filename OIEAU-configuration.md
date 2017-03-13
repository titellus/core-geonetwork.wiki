# Source code, build & download

* Build is made by Jenkins: http://ci.titellus.net/job/GeoNetwork-IOW/
* WAR is available here: http://files.titellus.net/geonetwork/oieau/

# Nodes

## Catalogue ECCA

* startup.bat

```

java -Xms2g -Xmx4g -Dmime-mappings=..\web\geonetwork\WEB-INF\mime-types.properties ^
	-Dgeonetwork.dir=C:/Apps/Geonetwork/datadir/geonetwork ^
	-Dcat_ecca.dir=C:/Apps/Geonetwork/datadir/cat_ecca ^
	-Dgeonetwork.schema.dir=C:/Apps/Geonetwork/web/geonetwork/WEB-INF/data/config/schema_plugins ^
	-Dgeonetwork.codelist.dir=C:/Apps/Geonetwork/web/geonetwork/WEB-INF/data/config/codelist ^
	-DSTOP.PORT=8079 -Djava.awt.headless=true -DSTOP.KEY=geonetwork -jar start.jar

```

```
  <context:property-placeholder location="file:/${cat_ecca.dir}/jdbc.properties" 
                                file-encoding="UTF-8"
                                ignore-unresolvable="true" order="1"/>

```

* Mise à jour des URLS
```
UPDATE metadata SET data = replace(data, 'catunece', 'cat_eecca');
```

## TODO

* Colombie
* Equateur
* ...

# Configuration