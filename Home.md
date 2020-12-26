The osmhistorydb-ch wiki

General:
* Debian
* CLI tool "OSM-PostgreSQL-Experiments" (ope): https://github.com/osmcode/osm-postgresql-experiments , z.B. `src/ope -H 000.osc.gz obj=o%o.I.v.d.c.t.i.T.x.y.N.M.`
* CLI tool "osm_pg_db_clipper" (Python, License GPL3): remove 1. nodes outside (CH) boundary (... `NOT st_contains(ch.geom, nodes.geom)`), 2. remove ways by missing node_id, 3. remove rels by missing nwr members.

Notes: 
* History Files: https://download.geofabrik.de/europe/switzerland.html 
* Boundary CH: https://planet.osm.ch/switzerland-exact.poly 
* osm-history-renderer (unmaintained): https://github.com/MaZderMind/osm-history-renderer

Tool Chain:
* Initialize: `src/ope -H switzerland.osh ...`
* Find initial minutely seq. no. nnn. manually with timestamp (or automagically using pyosmium) 
* Repeat 
  * Download minutely change file using wget (or pyosmium getchange ...)
  * Create nnn.pgsql using `src/ope -H nnn.osc.gz nodes=n%I.v.d.c.t.i.T.x.y ways=w%I.v.d.c.t.i.T.N. relations=r%I.v.d.c.t.i.T.M.`
  * `psql -U user -d osmhistorydb < nodes.pgsql` 
  * `psql -U user -d osmhistorydb < ways.pgsql`
  * `psql -U user -d osmhistorydb < relations.pgsql`
  * `osm_pg_db_clipper.py osmhistorydb -boundary switzerland-exact.poly` 
* tbc.