
```sql
SELECT pck_id, file_id, file_type,
       ingest.layer_file_geomtype(file_id),
       (feature_asis_summary->>'n')||' '||(feature_asis_summary->>'n_unit') as vol 
FROM ingest.layer_file;
```

pck_id | file_id | file_type |   layer_file_geomtype   |      vol       
--------|---------|----------|-------------------------|----------------
27.1 |       1 | shp       | {point,geoaddress_none} | 154067 points
   27.1 |       2 | shp       | {line,via_full}         | 31198 segments
   27.1 |       3 | shp       | {poly,nsvia_full}       | 94 polygons


