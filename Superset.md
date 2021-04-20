To create a Superset Dashboard, based on osmhistorydb, you first need to find out your Superset Version.
Older Version may not Support virtual Datasets.
If your Version doesn't, you will have to create a View in the Database and add it to Superset as a Dataset. You need this, because Superset can't Query the Tables with Database specific functions outside of the SQL Lab.

## Dataset
To create a Dataset, you just need your Query, which selects the Data you need for your Charts, which can't be accessed with standard sql functions, and saves it into Columns. If you
execute the Query in the SQL Lab, it will show a Button 'Explore', with which a virtual Dataset can be created. After that, you can use it to create Charts.

### Example Dataset
```
select nwr.id, nwr.version, nwr.deleted, nwr.changeset_id, nwr.created, nwr.uid, users.username, (nwr.tags ->> 'addr:housenumber') as housenumber, (nwr.tags ->> 'addr:housename') as housename, (nwr.tags ->> 'addr:street') as street, (nwr.tags ->> 'addr:place') as place, nwr.tags, nwr.typ, nwr.lat, nwr.lon from (
	select nodes.id, nodes.version, nodes.deleted, nodes.changeset_id, nodes.created, nodes.uid, nodes.tags, 'node' as typ, nodes.lat, nodes.lon from nodes
	union
	select ways.id, ways.version, ways.deleted, ways.changeset_id, ways.created, ways.uid, ways.tags, 'way' as typ, Null::real as lat, Null::real as lon from ways
	union
	select relations.id, relations.version, relations.deleted, relations.changeset_id, relations.created, relations.uid, relations.tags, 'relation' as typ, Null::real as lat, Null::real as lon from relations
) as nwr
left join users
on nwr.uid = users.uid
where created >= '2021-01-14'::date and created <= '2021-02-14'::date;
```

## View
If you have to create a View, you can also do that from the SQL Lab, and than import it as a Dataset.

### Example View
```
begin;
create view test_view as
select nwr.id, nwr.version, nwr.deleted, nwr.changeset_id, nwr.created, nwr.uid, users.username, (nwr.tags ->> 'addr:housenumber') as housenumber, (nwr.tags ->> 'addr:housename') as housename, (nwr.tags ->> 'addr:street') as street, (nwr.tags ->> 'addr:place') as place, nwr.tags, nwr.typ, nwr.lat, nwr.lon from (
	select nodes.id, nodes.version, nodes.deleted, nodes.changeset_id, nodes.created, nodes.uid, nodes.tags, 'node' as typ, nodes.lat, nodes.lon from nodes
	union
	select ways.id, ways.version, ways.deleted, ways.changeset_id, ways.created, ways.uid, ways.tags, 'way' as typ, Null::real as lat, Null::real as lon from ways
	union
	select relations.id, relations.version, relations.deleted, relations.changeset_id, relations.created, relations.uid, relations.tags, 'relation' as typ, Null::real as lat, Null::real as lon from relations
) as nwr
left join users
on nwr.uid = users.uid
where created >= '2021-01-14'::date and created <= '2021-02-14'::date;
commit;
```

#### Notes:
- Because of the Size of the Tables, it is recommended to increase the query timeout on the Database.
- More Information to Superset: https://openschoolmaps.ch/pages/materialien.html