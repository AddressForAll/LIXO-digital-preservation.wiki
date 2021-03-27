## Admin2

Obtendo os códigos de país (admin_level=2).

1. [Query SparQL Wikidata](https://query.wikidata.org/#%23%20Countries%20and%20its%20codes%0ASELECT%20%3Fcode%20%28MAX%28%3Fnum%29%20as%20%3Fisonum%29%20%3Fitem%20%3FitemLabel%20%28MIN%28%3FofficialLab%29%20as%20%3FnativeName%29%20%0A%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%23%28MAX%28%3FosmId%29%20as%20%3FosmId_max%29%0A%20%20%20%20%20%20%28MIN%28%3Ftel%29%20as%20%3Ftel_ccc%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP297%20%3Fcode.%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP299%20%3Fnum.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP1705%20%3FofficialLab.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP474%20%3Ftel%20.%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%22.%20%7D%20%20%0A%7D%0AGROUP%20BY%20%3Fcode%20%20%3Fitem%20%3FitemLabel%0AORDER%20BY%20%3Fcode) and save CSV as `jurisdictions_int.csv`.

2. SQL Load

3. SQL insert

-------

```sparql 
# Countries and its codes
SELECT ?code (MAX(?num) as ?isonum) ?item ?itemLabel (MIN(?officialLab) as ?nativeName) 
      (MIN(?osmId) as ?osmId_min)
      (MIN(?tel) as ?tel_ccc)
WHERE
{
  ?item wdt:P297 ?code.
  OPTIONAL{?item wdt:P299 ?num.}
  OPTIONAL{?item wdt:P1705 ?officialLab.}
  OPTIONAL{?item wdt:P402 ?osmId .}
  OPTIONAL{?item wdt:P474 ?tel .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "en". }  
}
GROUP BY ?code  ?item ?itemLabel
ORDER BY ?code
```

```sql
CREATE TABLE tmp1_jur (
   code text,isonum text,item text,itemLabel text,nativeName text,osmId_min text, tel_ccc text
);
COPY tmp1_jur FROM '/tmp/pg_io/jurisdiction_int.csv' CSV HEADER;

INSERT INTO optim.jurisdiction (
   osm_id, jurisd_base_id, jurisd_local_id, name, parent_abbrev, abbrev, wikidata_id, lexlabel,
   isolabel_ext, ddd, info,admin_level,parent_id, name_en
   )
 SELECT COALESCE(osm_id,-wikidata_id), jurisd_base_id, jurisd_local_id, name, parent_abbrev, abbrev, wikidata_id, lexlabel,
   isolabel_ext, ddd, info,admin_level,parent_id, name_en
 FROM (
   SELECT osmId_min::bigint as osm_id,
        iif(isonum ~ '^\d+$',isonum::int, -((ascii(code)-65)*26+ascii(substr(code,2))-65)) jurisd_base_id,
        0 as jurisd_local_id,
        COALESCE(nativeName,itemLabel) as name,
        'int' as parent_abbrev,
        code as abbrev, 
        replace(item,'http://www.wikidata.org/entity/Q','')::bigint wikidata_id,
        lower(code) as lexlabel,
        code as isolabel_ext, 
        replace(tel_ccc,'+','')::int as ddd,
        NULL::jsonb as info, 
        2 as admin_level,
        NULL::bigint as parent_id,
        itemLabel as name_en
  FROM tmp1_jur
) t where abbrev!='BR' and osm_id NOT IN (5441968,2323309);

DROP TABLE tmp1_jur;

COPY (
  select abbrev, osm_id, jurisd_base_id, name_en, name, wikidata_id, ddd as ccc,
   iif( abbrev='BR', 'ACTIVE'::text, iif(abbrev in ('CL', 'CO', 'EC', 'PE', 'VE'), 'PREPARING'::text, 'backlog') ) as status_dataset
  from  optim.jurisdiction 
  where admin_level=2
  order by abbrev
) TO '/tmp/pg_io/jurisdic_int-out.csv' CSV HEADER;
```

## Países Admin4 and Admin8
Ver [[Preparo financiado pela MS Latam5]].


----

## Lembretes

```
alter table optim.jurisdiction add column name_en text; 
update optim.jurisdiction set name_en='Brazil', ddd=55, lexlabel='br' where abbrev='BR' and osm_id=59470;
```