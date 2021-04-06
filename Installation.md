Ausgangssituation:
- Ubuntu 20.04
- PostgreSQL 12, PostGIS
- Cronjob
- python3
- pip

Zusätzlich installieren/ einrichten:
- ope
    - cmake
    - C++
        - Build Essential
        - Osmium
        - Boost

- ChangesetMD
    - git clone https://github.com/mvexel/ChangesetMD.git
    - install requirements
    - download Changesets (https://planet.openstreetmap.org/)
    - python changesetmd.py -d osmhistorydb -c -f [path]/changeset-latest.osm -g
    - update sequence number in db (https://github.com/ToeBee/ChangesetMD#replication)
- Clipper
    - git clone https://github.com/sosm/osmhistorydb-ch.git
    - git clone https://github.com/osmcode/osm-postgresql-experiments.git
        - build with cmake
    - osh file from https://download.geofabrik.de/europe/switzerland.html
    - [path]/src/ope -H switzerland-internal.osh.pbf nodes=n%I.v.d.c.t.i.T.Gp ways=w%I.v.d.c.t.i.T.N. relations=r%I.v.d.c.t.i.T.M. users=u%i.u.
        - psql -U user -d osmhistorydb -f users.sql
        - psql -U user -d osmhistorydb -f relations.sql
        - psql -U user -d osmhistorydb -f ways.sql
        - psql -U user -d osmhistorydb -f nodes.sql
    - Adding indexes to tables
        - psql -U user -d osmhistorydb -f indexes.sql
    - pip install osmium / sudo apt install pyosmium
    - pyosmium-get-changes -O [osh-file] -f sequence.state
    - adjust paths in insert_expanded.sh
    - start cronjob
- Cronjob
    - every hour/ minute
        - */10 * * * * bash [path]/insert_expanded.sh