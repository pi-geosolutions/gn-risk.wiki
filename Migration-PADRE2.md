# Migration Niger
## Installation Tomcat

```
sudo tomcat7-instance-create -p 8381 -c 8306 /var/lib/tomcat-niger
cd /var/lib
sudo chown -R tomcat7 tomcat-niger/
sudo chgrp -R tomcat7 tomcat-niger/
```

Comment  line in /var/lib/tomcat-niger/bin/setenv.sh
```
8 #JDK_DIRS="/usr/lib/jvm/java-6-openjdk /usr/lib/jvm/java-6-sun /usr/lib/jvm/java-1.5.0-sun /usr/lib/j2sdk1.5-sun /usr/lib/j2sdk1.5-ibm"
```

Create a `/etc/init.d/tomcat-niger from tomcat-gn` (replace tomcat-gn by tomcat-niger)
Idem pour `/etc/default/tomcat-niger` (Sinon il ne trouvera pas le JAVA_HOME et les info mémoire)

```
sudo cp /etc/init.d/tomcat-gn /etc/init.d/tomcat-niger
sudo cp /etc/default/tomcat-gn /etc/default/tomcat-niger
```

Migration Java8
```
sudo apt-get install oracle-java8-installer
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

Changer le JAVA_HOME dans /opt/default/tomcat-niger

## Migrate DATA_DIR
```
sudo cp -r /home/jean/tomcat7/data/ne-risk-gn2_10-datadir/ /var/lib/tomcat-niger/work/ne-risk-gn3-datadir
```

Remove index and spatial index

Remove `data/metadata_subversion` (conflit avec la variable geonet:dburl)

Add line in tomcat conf
`/var/lib/tomcat-niger/bin/setenv.sh`

Add
```
JAVA_OPTS="$JAVA_OPTS \               -Dgeonetwork.data.dir=/var/lib/tomcat-niger/work/ne-risk-gn3-datadir/data/metadata_data"
```
On laisse les schema, codelist et formatter dans ceux de la webapp car communs GN


## Backup BD
```
pg_dump -f /tmp/sn_risk_gn2_10.backup sn_risk_gn2_10
createdb -O geonetwork sn_risk_gn3
psql -d sn_risk_gn3 < /tmp/sn_risk_gn2_10.backup
```

Dans `geonetwork/WEB-INF/config-db/jdbc.properties`
```
 jdbc.username=geonetwork
 jdbc.password=geonetwork
 jdbc.database=sn_risk_gn3
 jdbc.host=localhost
 jdbc.port=5432
```

Restart tomcat

Update records if needed
```
UPDATE metadata SET data = replace(data,'sn-risk.pigeo.fr:80/sn-risk-gn2_10','dev.padre2.pigeo.fr/geonetwork');
```
Attention au type de geoportal.filabels json

