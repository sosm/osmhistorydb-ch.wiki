Welcome to the osmhistorydb-ch wiki!

General:
* Debian
* Tools: https://ifs.hsr.ch/Geometa-Lab.12520+M5ef515c82a3.0.html?&L=4 , z.B. `src/ope -H 000.osc.gz obj=o%o.I.v.d.c.t.i.T.x.y.N.M.`
* Ausschneiden: Python
* Good to know: https://planet.osm.ch/switzerland-exact.poly 

Tool Chain:
* Initialize: `src/ope -H liechtenstein.osh ...`
* Find initial minutely seq. no. nnn.
* Repeat 
**   Download minutely change file using wget or pyosmium getchange
**   Create nnn.pgsql using `src/ope -H nnn.osc.gz node=n%I.v.d.c.t.i.T.x.y way=w%I.v.d.c.t.i.T.N. rels=r%I.v.d.c.t.i.T.M.`
**   `psql < node.pgsql` ; `psql < ways.pgsql` ; `psql < relspgsql`
**   ourtool.py mydb  -- remove outside boundary 1. node by location, 2. way by missing node_id, 3. rels by missing nwr members.
** until false