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
    - python changesetmd.py -d osmhistorydb -c -f /tmp/changeset-latest.osm -g
    - update osm_changeset_state set last_sequence = 4318736;
- Clipper
    - git clone https://github.com/osmcode/osm-postgresql-experiments.git
    - build with cmake
    - osh file from https://download.geofabrik.de/europe/switzerland.html
    - src/ope -H liechtentein.osh.pbf nodes=n%I.v.d.c.t.i.T.x.y. ways=w%I.v.d.c.t.i.T.N. relations=r%I.v.d.c.t.i.T.M. users=u%i.u.
        - psql -U user -d osmhistorydb -f users.sql
        - psql -U user -d osmhistorydb -f relations.sql
        - psql -U user -d osmhistorydb -f ways.sql
        - psql -U user -d osmhistorydb -f nodes.sql
- Cronjob
    - jede Stunde/ Minute
        - ChangesetMD
            - *\5 * * * * * python3 [path]/changesetmd.py -d osmhistorydb -r
        - clipper
            -tbd.