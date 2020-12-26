The osmhistorydb-ch wiki

General:
* Debian
* CLI tool "OSM-PostgreSQL-Experiments" (ope): https://github.com/osmcode/osm-postgresql-experiments , z.B. `src/ope -H 000.osc.gz obj=o%o.I.v.d.c.t.i.T.x.y.N.M.`
* CLI tool ourtool zum Ausschneiden mittels Python (License GPL3 - like ope): remove outside boundary 1. node by location, 2. way by missing node_id, 3. rels by missing nwr members.

Notes: 
* Boundary CH: https://planet.osm.ch/switzerland-exact.poly 
* osm-history-renderer (unmaintained): https://github.com/MaZderMind/osm-history-renderer

Tool Chain:
* Initialize: `src/ope -H liechtenstein.osh ...`
* Find initial minutely seq. no. nnn. manually with timestamp (or automagically using pyosmium) 
* Repeat 
  * Download minutely change file using wget (or pyosmium getchange ...)
  * Create nnn.pgsql using `src/ope -H nnn.osc.gz nodes=n%I.v.d.c.t.i.T.x.y ways=w%I.v.d.c.t.i.T.N. relations=r%I.v.d.c.t.i.T.M.`
  * `psql -U user -d osmhistorydb < nodes.pgsql` 
  * `psql ... < ways.pgsql`
  * `psql ... < relations.pgsql`
  * ourtool.py mydb
* tbc.