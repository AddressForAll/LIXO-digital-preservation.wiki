Ver também [[make generator study]].

Usando `pip3 install chevron` e [Mustache](https://en.wikipedia.org/wiki/Mustache_(template_system)) para os templates de makefile.

## Profile
Lembretes para se cararacterizar o perfil  do dado ingerido. 
```sql
-- BOX_AREA in km2 = select round(st_area(ST_OrientedEnvelope(st_collect(ST_Transform(geom,4326))),true)/1000000,1) as box_km2 FROM eixos;
-- amostragem:
select properties from ingest.feature TABLESAMPLE BERNOULLI ( 100*3.0/(select count(*) from ingest.feature)  );
-- Charateristic size, c, and its statistical profile on the geometric transformation.
-- LINE: 
SELECT  COUNT(*)  n, -- box_area? box_diagonal
        round( SUM(c_orig) )  c_orig_tot,
        round( SUM(c_transf) )  c_transf_tot,
        round( PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY c_orig) )  c_orig_mdn,        
        round( SUM(abs(diff)) )  diff_tot,
        round( PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY (diff)) , 3)  diff_mdn,
        round( AVG(abs(diff)) , 3)  diff_avg,
        round( STDDEV_POP(diff) , 3)  diff_dev,
        round( MAX( diff_perc ) , 4)  diff_perc_max,
        round( AVG( diff_perc ) , 4)  diff_perc_avg, 
        round( STDDEV_POP( diff_perc ) , 4)  diff_perc_dev
FROM (
        SELECT *, c_orig-c_transf AS diff,
               100*abs(c_orig-c_transf)/c_orig AS diff_perc
        FROM (
           SELECT st_length(geom) c_orig,
                  st_length(ST_Transform(geom,4326),true) c_transf 
           FROM eixos
           WHERE geom IS NOT NULL
        ) t1
) t2
WHERE c_orig>0.0;

-- ST_Envelope(union
-- POLY = ST_Area, diff(POINT) = ST_Distance(orig,transf) 
```

Exemplo de Santos, pk22. *box_km2 = 636.1*.

  n   | c_orig_tot | c_transf_tot | c_orig_mdn | diff_tot | diff_mdn | diff_avg | diff_dev | diff_perc_max | diff_perc_avg | diff_perc_dev 
------|------------|--------------|------------|----------|----------|----------|----------|---------------|---------------|---------------
 9521 |    1473890 |      1474479 |         87 |      589 |   -0.035 |    0.062 |    0.110 |        0.0400 |        0.0400 |        0.0000

## Lembretes

* Detectando formato retangular dos lotes ou quadras (estes podem ter centroide projetado na rua diretamente). https://gist.github.com/ppKrauss/3810651
* ...

## Preparo do GeoJSON
Nunca esquecer que Prefeituras (gov.br) são Microsoft, e Microsoft não respeita padrões, dificulta ainda hoje os usuários a produzirem texto aberto interoperável UTF8, [o usual é  Windows-1252](https://superuser.com/a/609056/276588)

1. aplicar dos2unix
2. verificar encode
3. aplicar inconv ou similar

```
file -i num_predial_curitiba_201902_distancia_20metros_eixo_rua.geojson 
num_predial_curitiba_201902_distancia_20metros_eixo_rua.geojson: text/plain; charset=utf-8
```
## Carga de GeoJSON
Ver erro "No space left on device" em https://stackoverflow.com/a/50835983/287948

```sh
psql ingest2 -c "                           
create table curitiba_pts AS
 select (properties->'gid')::bigint as gid, properties - 'gid' AS properties, geom
 from  geojson_readfile_features('/tmp/pg_io/num_predial_curitiba_201902_distancia_20metros_eixo_rua.geojson') LIMIT 1000
;
"
```

Uma das alternativas seria explodir o JSON em partes para não ter esse problema.

Ver https://stedolan.github.io/jq/
e exemplos de pipes em  https://unix.stackexchange.com/questions/435413/using-jq-within-pipe-chain-produces-no-output  ...

NOVA LIB:
```sql
CREATE SCHEMA IF NOT EXISTS ingest;

CREATE TABLE ingest.feature_type (
  ftid smallint PRIMARY KEY NOT NULL,
  ftname text NOT NULL CHECK(lower(ftname)=ftname), 
  geomtype text NOT NULL CHECK(lower(geomtype)=geomtype),
  info jsonb, 
  UNIQUE (ftname)
);
INSERT INTO ingest.feature_type VALUES 
  (1,'address-full',   'none',     '{"description":"Cadastral address (via_id,via_name,number,postal_code,etc)."}'::jsonb),
  (2,'address-basic',  'none',     '{"description":"Cadastral address with only via_name and number."}'::jsonb),
  (3,'address-ext',    'none',     '{"description":"Cadastral address with via_name, number and ID for external metadata."}'::jsonb),
  (4,'address-cmpl',   'none',     '{"description":"Cadastral address complement of Geo-address."}'::jsonb),
  (5,'address-part',   'none',     '{"description":"Cadastral address partial complement of Geo-address."}'::jsonb),

  (11,'geoaddress-full',    'point',     '{"description":"Geo-address point with all attributes, via_name and number."}'::jsonb),
  (12,'geoaddress-extvia',  'point',     '{"description":"Geo-address point with number but external via metadata."}'::jsonb),
  (13,'geoaddress-novia',   'point',     '{"description":"Geo-address point with number but no via metadata."}'::jsonb),
  (14,'geoaddress-ext',     'point',     '{"description":"Geo-address point-only, all metadata external."}'::jsonb),
  (15,'geoaddress-none',    'point',     '{"description":"Geo-address point-only, no metadata."}'::jsonb),

  (21,'via-full',       'line',      '{"description":"Via line with official name and optional code, as attributes"}'::jsonb),
  (22,'via-ext',        'line',      '{"description":"Via line with external metadata"}'::jsonb),
  (23,'via-none',       'line',      '{"description":"Via line with no metadata"}'::jsonb),

  (31,'building-full',   'poly',    '{"description":"Building polygon with all attributes, via_name and number."}'::jsonb),
  (32,'building-extvia', 'poly',    '{"description":"Building polygon with number but external via metadata."}'::jsonb),
  (33,'building-novia',  'poly',    '{"description":"Building polygon with number but no via metadata."}'::jsonb),
  (34,'building-ext',    'poly',    '{"description":"Building polygon-only, all metadata external."}'::jsonb),
  (35,'building-none',   'poly',    '{"description":"Building polygon-only, no metadata."}'::jsonb),

  (41,'lot-full',   'poly',    '{"description":"Lot polygon with all attributes, main via_name and number."}'::jsonb),
  (42,'lot-extvia', 'poly',    '{"description":"Lot polygon with main number but external via metadata."}'::jsonb),
  (43,'lot-novia',  'poly',    '{"description":"Lot polygon with main number but no via metadata."}'::jsonb),
  (44,'lot-ext',    'poly',    '{"description":"Lot polygon-only, all metadata external."}'::jsonb),
  (45,'lot-none',   'poly',    '{"description":"Lot polygon-only, no metadata."}'::jsonb),

  (51,'nsvia-full',   'poly',    '{"description":"Namespace of vias (bairro) polygon with metadata"}'::jsonb),
  (52,'nsvia-ext',    'poly',    '{"description":"Namespace of vias (bairro) polygon with external metadata"}'::jsonb),
  (53,'nsvia-none',   'poly',    '{"description":"Namespace of vias (bairro) polygon with no metadata"}'::jsonb)
;

CREATE TABLE ingest.file (
  file_id serial NOT NULL PRIMARY KEY,
  ftid smallint NOT NULL REFERENCES ingest.feature_type(ftid),
  file_type text,  -- csv, geojson, shapefile, etc.
  file_meta jsonb
);

CREATE TABLE ingest.tmp_geojson_feature (
  file_id int NOT NULL REFERENCES ingest.file(file_id),
  feature_id int,
  feature_type text,
  properties jsonb,
  jgeom jsonb,
  UNIQUE(file_id,feature_id)
);

CREATE TABLE ingest.feature (
  file_id int NOT NULL REFERENCES ingest.file(file_id),
  feature_id int NOT NULL,
  properties jsonb,
  geom geometry,
  UNIQUE(file_id,feature_id)
);

-----
CREATE or replace FUNCTION ingest.geojson_load(
    p_file text, -- absolute path and filename, test with '/tmp/pg_io/EXEMPLO3.geojson'
    p_ftid int,  -- REFERENCES ingest.feature_type(ftid)
    p_ftype text DEFAULT NULL,
    p_to4326 boolean DEFAULT true
) RETURNS text AS $f$

  DECLARE
    q_file_id integer;
    jins_count bigint;
    q_ret text;
  BEGIN
 
  INSERT INTO ingest.file(ftid,file_type,file_meta)
     SELECT p_ftid::smallint,
            COALESCE( p_ftype, substring(p_file from '[^\.]+$') ),
            geojson_readfile_headers(p_file)
     RETURNING file_id INTO q_file_id;
  
  WITH jins AS (
    INSERT INTO ingest.tmp_geojson_feature
     SELECT * 
     FROM geojson_readfile_features_jgeom(p_file, q_file_id )
    RETURNING 1
   ) 
   SELECT COUNT(*) FROM jins INTO jins_count;
   
  WITH ins2 AS (
    INSERT INTO ingest.feature
     SELECT file_id, feature_id, properties, 
            CASE WHEN p_to4326 AND ST_SRID(geom)!=4326 THEN ST_Transform(geom,4326) ELSE geom END
     FROM (
       SELECT file_id, feature_id, properties,
              ST_GeomFromGeoJSON(jgeom) geom
       FROM ingest.tmp_geojson_feature
       WHERE file_id = q_file_id
     ) t
    RETURNING 1
   )
   SELECT 'Inserted in tmp '|| jins_count ||' items from file_id '|| q_file_id
         ||E'.\nInserted in feature '|| (SELECT COUNT(*) FROM ins2) ||' items.'
         INTO q_ret;
         
  DELETE FROM ingest.tmp_geojson_feature WHERE file_id = q_file_id;
  RETURN q_ret;
 END;
$f$ LANGUAGE PLpgSQL;
```