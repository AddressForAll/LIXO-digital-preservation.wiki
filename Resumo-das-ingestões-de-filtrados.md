
```sql
SELECT pck_id, (ingest.layer_file_geomtype(file_id))[2] as Feature_type,
       file_id, file_type,
       feature_asis_summary->>'bbox_km2' AS bbox_km2,
       (feature_asis_summary->>'n')||' '||(feature_asis_summary->>'n_unit') as vol,
       (feature_asis_summary->>'size')||' '||(feature_asis_summary->>'size_unit') as size
FROM ingest.layer_file order by 1,2;
```

pck_id |  feature_type   | file_id | file_type | bbox_km2 |       vol       |  size   
-------|-----------------|---------|-----------|----------|---------------|----
27.1 | geoaddress_none |       4 | shp       | 618      | 154067 points   | 
   27.1 | nsvia_full      |       5 | shp       | 927      | 94 polygons     | 472 km2
   27.1 | via_full        |       6 | shp       | 923      | 31198 segments  | 3913 km
   58.1 | block_full      |       3 | shp       | 527      | 10921 polygons  | 205 km2
   58.1 | parcel_ext      |       2 | shp       | 520      | 227146 polygons | 194 km2
   58.1 | via_full        |       1 | shp       | 765      | 32119 segments  | 3256 km

* [pk027](https://github.com/AddressForAll/digital-preservation-BR/tree/master/data/in/RS/PortoAlegre/_pk027) ([YAML](https://github.com/AddressForAll/digital-preservation-BR/tree/master/data/in/RS/PortoAlegre/_pk027/make_conf.yaml))
* [pk058](https://github.com/AddressForAll/digital-preservation-BR/tree/master/data/in/SP/RibeiraoPreto/_pk058/) ([YAML](https://github.com/AddressForAll/digital-preservation-BR/tree/master/data/in/SP/RibeiraoPreto/_pk058/make_conf.yaml))
