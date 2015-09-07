Le Module GPS tracking permet de rendre le Raspberry pi autonome en prise de mesure géographique (point) toute les minutes.

L'antenne GPS retenue est une BU-353-S4:

>Le BU-353-S4 est un récepteur GPS USB hautement sensible, avec un jeu de puces très peu gourmand en énergie, dans un format ultra-compact.  Le BU-353-S4 est alimenté par un jeu de puce SiRF Star IV offrant d'excellentes performances même sous de denses feuillages. Grâce à la technologie SiRF CGEE (Client Generated Extended Ephemeris), il est capable de prévoire la positions des satellites jusqu'à trois jours d'avance afin de réduire le temps de démarrage à froid de moins de 15 secondes sans nécéssiter d'assistance réseau.

>Le mode MicroPower du BU-353-S4 permet au récepteur de toujours se trouver en conditions de démarrage à chaud tout en consommant très peu d'énérgie.

**1. Installation de GPSD**

>gpsd est un démon de service qui surveille un ou plusieurs GPS ou récepteurs AIS connecté à un ordinateur hôte via les ports série ou USB, ce qui rend toutes les données sur l'emplacement / course / vitesse des capteurs disponibles pour être interrogé sur le port TCP 2947 de l'ordinateur hôte .

>http://www.catb.org/gpsd/

```sudo apt-get update```

```sudo apt-get install gpsd gpsd-clients python-gps```

Modifier le fichier gpsd.hotplug pour que ça hotplug 

```nano /lib/udev/gpsd.hotplug```

Ajouter

```chmod a+rw $DEVNAME```

dessus de la ligne qui dit

```gpsdctl $ACTION $DEVNAME```

Presse CTRL and O together to save

Presse CTRL and X together to exit the file

Redémarrer les services et tester si ça marche

```/etc/init.d/gpsd restart```

```gpsd /dev/ttyUSB0 -F /var/run/gpsd.sock```

```cgps -s```

Cette dernière commande ouvre le visualiseur.

**2. Installation GPSBABEL**

> GPSBabel est un logiciel permettant de:

>Récupérer/envoyer les points de passages (waypoints), les traces (tracks) et routes vers un appareil GPS.

>Les convertir entre les différents formats GPS et logiciels de cartographie.

Le paramétrage ci-dessous de GPSBabel correspond à mon besoin, c'est à dire, récupérer un point GPS toute les minutes sauf si il est à moins de 5 mètres du dernier point.


```sudo apt-get install gpsbabel```

Récupèrer les 10 premières ligne nmea du gps (suffisant si l'on veux récupérer un seul point)

```gpspipe -d -r -n10 -o /home/pi/test3.nmea```

créer un fichier de style pour la conversion vers csv

```nano /home/pi/style.style```

Et Rajouter 

```#gpsbabel XCSV style file```
```#```
```#Format: Tab delimited useful for OpenOffice, Ploticus etc.```
```DESCRIPTION		Tab delimited fields useful for OpenOffice, Ploticus etc.```
```# FILE LAYOUT DEFINITIONS:```
```FIELD_DELIMITER		;```
```RECORD_DELIMITER	NEWLINE```
```BADCHARS		;```
```# HEADER STUFF:```
```PROLOGUE	lati;longi;alt;dist;speed;timing```
```# INDIVIDUAL DATA FIELDS:```
```IFIELD	LAT_DECIMAL, "", "%f"```
```IFIELD	LON_DECIMAL, "", "%f"```
```IFIELD	ALT_METERS, "", "%f"```
```IFIELD	PATH_DISTANCE_KM, "", "%f"```
```IFIELD	PATH_SPEED, "", "%f"```
```IFIELD  GMT_TIME,"","%Y-%m-%d %I:%M:%S %p"```


-----------------------------------

#lance la conversion nmea vers csv personalisé
 gpsbabel -i nmea -f /home/pi/test3.nmea -x position,distance=5m -o xcsv,style="/home/pi/style.style"  -F /home/postgres/main/test3.csv

#créer une table postgresql:
------------------------------------------
CREATE TABLE tracking
(
  id serial NOT NULL,
  lati numeric,
  longi numeric,
  alt numeric,
  dist numeric,
  speed numeric,
  timing timestamp without time zone,
  CONSTRAINT pk_tracking PRIMARY KEY (id),
  CONSTRAINT uniq_latlong UNIQUE (lati, longi)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE tracking
  OWNER TO docker;
----------------------------------


#créer fichier /home/postgres/main/copy.sh pour automatiser de transfert vers postgresql

------------------
#!/bin/sh

dbname="track"
psql $dbname  << EOF
COPY tracking (lati,longi,alt,dist,speed,timing) FROM '/var/lib/postgresql/9.4/main/test3.csv' WITH DELIMITER ';' CSV ;
EOF
-----------------

docker exec postgis_slony sh /var/lib/postgresql/9.4/main/copy.sh
___________
# script crontab 
# créer un fichier /home/pi/cron_track.sh

--------------
#!/bin/sh


gpspipe -d -r -n10 -o /home/pi/test3.nmea
sleep 1s
gpsbabel -i nmea -f /home/pi/test3.nmea -x position,distance=5m -o xcsv,style="/home/pi/style.style"  -F /home/postgres/main/test3.csv
sleep 1s
docker exec postgis_slony sh /var/lib/postgresql/9.4/main/copy.sh

--------------

chmod +x /home/pi/cron_track.sh

____________________

####sous qgis

#requête de transformation lat long vers geom 2154

CREATE OR REPLACE VIEW tracking_view AS 
 SELECT tracking.id AS gid,
    st_transform(st_setsrid(st_makepoint(tracking.longi::double precision, tracking.lati::double precision), 4326), 2154)::geometry(Point,2154) AS the_geom,
    tracking.alt AS altimetrie,
    tracking.dist AS distance,
    tracking.speed,
    tracking.timing
   FROM tracking;

ALTER TABLE tracking_view
  OWNER TO postgres;

#trasfmormation hélice circulaire

( "R" *( cos(  "x" )))

( "R" *( sin(  "y" )))

#pour trouver R
SELECT 
ST_XMax(r) AS xmax,
ST_XMin(r) AS xmin,
ST_YMax(r) AS ymax,
ST_YMin(r) AS ymin,
ST_XMax(r)-ST_XMin(r) as difx,
ST_YMax(r)-ST_YMin(r) as dify
FROM 
 (SELECT ST_Collect(the_geom) AS r FROM tracking_view) AS foo;



#view

SELECT 
row_number() OVER () AS auto_id,

st_makepoint(
(select max(ST_XMAX(the_geom))- min(ST_XMIN(the_geom)) from tracking_view)*(cos(ST_Xmax(the_geom))),
(select max(ST_XMAX(the_geom))- min(ST_XMIN(the_geom)) from tracking_view)*(sin(ST_Ymax(the_geom)))
)
FROM tracking_view

__________________________

SELECT 
row_number() OVER () AS auto_id,
st_makepoint(
(select min(ST_XMIN(the_geom)) from tracking_view)+(((select max(ST_XMAX(the_geom))- min(ST_XMIN(the_geom)) from tracking_view)/2)*(cos(ST_Xmax(the_geom)))),
(select min(ST_yMIN(the_geom)) from tracking_view)+(((select max(ST_XMAX(the_geom))- min(ST_XMIN(the_geom)) from tracking_view)/2)*(sin(ST_Xmax(the_geom))))
)
FROM tracking_view












#############################################################################
#############################################################################

#gpspipe -r  | grep '^\$G' | tee test3.nmea

#gpsbabel -i nmea -f test3.nmea -o kml -F test3.kml

---------------------

gpspipe -d -r -o /home/pi/test3.nmea


gpsbabel -i gpx -f /home/pi/test3.gpx \
-x position,distance=5m \
-o csv -F /home/postgres/main/test3.csv

#gpsbabel -i nmea -f /home/pi/test3.nmea -o csv -F /home/pi/test3.csv

gpsbabel -i nmea -f /dev/ttyUSB0  -o gpx -F /home/pi/test3.gpx



--------------
gpsbabel -i nmea -f /home/pi/test3.nmea  -o gpx -F /home/pi/test3.gpx

gpsbabel -i gpx -f /home/pi/test3.gpx \
-x position,distance=5m \
-o csv -F /home/postgres/main/test3.csv


COPY test (x,y,z) FROM '/var/lib/postgresql/9.4/main/test3.csv' WITH DELIMITER ',' CSV ;


####################

sudo gpxlogger -d -f /home/pi/_trip_logs/trip_log_`date +"%Y%m%d_%H%M%S"`.txt -m 50

####################

COPY test (x,y,z) FROM '/var/lib/postgresql/9.4/main/test3.csv' WITH DELIMITER ',' CSV ;

PGPASSWORD=docker /usr/lib/postgresql/9.4/bin/psql track -p5432 -c docker << EOF COPY test (x,y,z) FROM '/var/lib/postgresql/9.4/main/test3.csv' WITH DELIMITER ',' CSV ;
------------------
#!/bin/sh

dbname="track"
psql $dbname  << EOF
COPY test (x,y,z) FROM '/var/lib/postgresql/9.4/main/test3.csv' WITH DELIMITER ',' CSV ;
EOF
-----------------
sh /var/lib/postgresql/9.4/main/copy.sh
----------------
docker exec postgis_slony sh /var/lib/postgresql/9.4/main/copy.sh


#############

xcsv,style="/home/pi/style.style" 


