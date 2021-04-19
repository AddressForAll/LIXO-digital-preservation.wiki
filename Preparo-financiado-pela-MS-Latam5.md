Cinco países eleitos na iniciativa MS-Latam5:

abbrev |jurisd_base_id|name_en|WikidataID|Subdivisões até cidade
-------|--------------|-----|----|----
CL|152|Chile|Q298|Região, Província, Comuna
CO|170|Colombia|Q739|Departamento, Município
EC|218|Ecuador|Q736|...
PE|604|Peru|Q419|Região, Província, Distrito
VE|862|Venezuela|Q717|...

As subdivisões até a escala de "cidade" podem variar, no Brasil temos estados e municíos; no Peru há uma divisão intermediária, a província.

## Preparo dos países

Inspeção visual da ISO_3166-2 do país na Wikipedia:

Link | Nome da subdivisão | name_en| Número de itens
-----|--------------------|---------------|-----
[ISO_3166-2:CL](https://en.wikipedia.org/wiki/ISO_3166-2:CL)|[Regiones de Chile](https://es.wikipedia.org/wiki/Regiones_de_Chile)|Regions|16
[ISO_3166-2:CO](https://en.wikipedia.org/wiki/ISO_3166-2:CO)|[Departamentos de Colombia](https://es.wikipedia.org/wiki/Departamentos_de_Colombia)|Departments|32+1
[ISO_3166-2:EC](https://en.wikipedia.org/wiki/ISO_3166-2:EC)|[Provincias de Ecuador](https://es.wikipedia.org/wiki/Provincias_de_Ecuador)|Provinces|24
[ISO_3166-2:PE](https://en.wikipedia.org/wiki/ISO_3166-2:PE)|[Departamentos del Peru](https://es.wikipedia.org/wiki/Departamentos_del_Per%C3%BA)|Regions|25+1
[ISO_3166-2:VE](https://en.wikipedia.org/wiki/ISO_3166-2:VE)|[Estados](https://en.wikipedia.org/wiki/States_of_Venezuela) (ou [Entidades federales](https://es.wikipedia.org/wiki/Anexo:Entidades_federales_de_Venezuela) ou [Dependencias federales](https://es.wikipedia.org/wiki/Dependencias_federales_de_Venezuela))|States|23+1+1

Nenhuma delas apresentou risco de ambiguidade com outra denominação ou critério de subdivisão. As ambiguidades terminológicas, como na Venezuela, não afetam os critérios ou metadados adotados. Nem todas as subdivisões correspondem ao conceito de [estados federados](https://es.wikipedia.org/wiki/Estado_federado).

## Importação Wikidata

Depois de `pip3 install chevron`.

Na Wikidata os *códigos ISO 3166-2* são expressos pela propriedade [P300](https://www.wikidata.org/wiki/Property:P300). Tomando como referência o Brasil, os metadados mínimos para uma subdivisão ISO de primeiro nível...

Exemplo do Chile:   [query CL](https://query.wikidata.org/#%23Regions%20of%20Chile%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%20%0A%20%20%20%20%20%20%20%28MIN%28%3Fcutcode%29%20as%20%3Flocal_id%29%20%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%20%28%27%27%20as%20%3Fldc%29%20%0AWHERE%20%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ298%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,local_id,osmId_min <br/>revisado. Local_id é CUT.
<!--
* [query CO](https://query.wikidata.org/#%23Regions%20of%20Colombia%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ739%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP1705%20%3FnativeName.%7D%0A%20%20%23SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%22.%20%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,osmId_min<br/>revisado, nao tem local_id

* [query EC](https://query.wikidata.org/#%23Regions%20of%20Ecuador%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%20%28MIN%28%3FLDCode%29%20as%20%3Fldc%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ736%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP473%20%3FLDCode.%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,osmId_min,ldc<br/>revisado, tem postal code hierarquisado (P281), tem LDC (P473),  não tem local_id.

* [query PE](https://query.wikidata.org/#%23Regions%20of%20Peru%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3Flocode%29%20as%20%3Flocal_id%29%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ419%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP844%20%3Flocode%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP473%20%3FLDCode.%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,local_id,osmId_min <br/> revisado. tem [código UBIGEO](https://es.wikipedia.org/wiki/Ubigeo)  (propriedade Wikidata P844), aparenmente mantido pela INEI, tem alguns LDCs.

* [query VE](https://query.wikidata.org/#%23Regions%20of%20Venezuela%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ717%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP844%20%3Flocode%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP473%20%3FLDCode.%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,osmId_min<br/> revisado. nao tem local_id

-->
Script `curl` no bash com chamada SparQL Wikidata, generalizado como template `getWikidata.mustache`:
```mustache
##
## _Qiso2_{{code}}_
## {{name}}, first administrative subdivisions and its ISO 3166-2 codes
##

curl -o wdquery-{{code}}.csv -G 'https://query.wikidata.org/sparql' \
     --header "Accept: text/csv"  \
     --data-urlencode query="
SELECT ?code ?item ?label_en ?label_es
       ({{#local_prop}}MIN(?numcod){{/local_prop}}{{^local_prop}}''{{/local_prop}} as ?local_id)
       (MIN(?osmId) as ?osmId_min)
       (MIN(?LDCode) as ?ldc)
WHERE
{
  ?item wdt:P300 ?code.
  ?item wdt:P17 wd:{{country_wd_id}}
  OPTIONAL{?item wdt:P402 ?osmId .}
  OPTIONAL{?item wdt:P473 ?LDCode.}
  {{#local_prop}}OPTIONAL{?item wdt:{{local_prop}} ?numcod .} {{/local_prop}}
  ?item rdfs:label ?label_en filter (lang(?label_en) = 'en').
  ?item rdfs:label ?label_es filter (lang(?label_es) = 'es').
}
GROUP BY ?code ?item ?label_en ?label_es
ORDER BY ?code
"
```
Rodando o template com cada uma das configurações inline:

```sh
python3 run_mustache.py --json_inline='{"code":"CL","country_wd_id":"Q298","name":"Chile","local_prop":"P6929"}' \
   -t getWikidata.mustache > getWikidata.sh
python3 run_mustache.py  --json_inline='{"code":"CO","country_wd_id":"Q739","name":"Colombia"}' \
   -t getWikidata.mustache >> getWikidata.sh
python3 run_mustache.py  --json_inline='{"code":"EC","country_wd_id":"Q736","name":"Ecuador"}' \
   -t getWikidata.mustache >> getWikidata.sh
python3 run_mustache.py  --json_inline='{"code":"PE","country_wd_id":"Q419","name":"Peru","local_prop":"P844"}' \
   -t getWikidata.mustache >> getWikidata.sh
python3 run_mustache.py  --json_inline='{"code":"VE","country_wd_id":"Q717","name":"Venezuela"}' \
   -t getWikidata.mustache >> getWikidata.sh

mv getWikidata.sh /tmp/pg_io/
cd /tmp/pg_io/
sh getWikidata.sh   # gera cada um dos arquivos "wdquery-{{code}}.csv"
```
Preparo: por exemplo base ingest2 sendo preparada.
```sh
psql "postgres://postgres@localhost/ingest2" -c "CREATE SCHEMA IF NOT EXISTS optim; DROP TABLE optim.jurisdiction;" 
pg_dump --format plain --table optim.jurisdiction "postgres://postgres@localhost/dl03t_main" \
    | psql "postgres://postgres@localhost/ingest2"
```
Exportação: 

1. Ao rodar `getWikidata.sh` são criados os arquivos CSV: CL-wdquery.csv  CO-wdquery.csv  EC-wdquery.csv  PE-wdquery.csv  VE-wdquery.csv.
2. SQL Load: 
```sql
CREATE SCHEMA IF NOT EXISTS optim; -- for pg_dump. Before transfer, ALTER SCHEMA optim RENAME TO ingest_optim;
DROP TABLE tmp1_jur;
CREATE TABLE tmp1_jur (
   code text,item text,label_en text,label_es text, local_id text, osmId_min bigint, ldc text
);

PREPARE tmp1_ins_select (text) AS
  INSERT INTO optim.jurisdiction (
   osm_id, jurisd_base_id, jurisd_local_id, name, parent_abbrev, abbrev, wikidata_id, lexlabel,
   isolabel_ext, ddd, info,admin_level,parent_id, name_en
 )
 SELECT COALESCE(osmId_min,-wikidata_id),
        t2.jurisd_base_id,        
        iif(local_id is not null,local_id::bigint, -wikidata_id) jurisd_local_id,
        COALESCE(label_es,label_en) as name,
        t2.pabbrev as parent_abbrev,
        abbrev_code as abbrev, 
        wikidata_id,
        lower(abbrev_code) as lexlabel, -- replace(lower(code,'-',';'))
        code as isolabel_ext, 
        replace(ldc,'+','')::int as ddd,
        NULL::jsonb as info,
        4 as admin_level,
        t2.parentid as parent_id,
        label_en as name_en
  FROM (
    SELECT *,  regexp_replace(code,'^[A-Z][A-Z]\-','') as abbrev_code,
           replace(item,'http://www.wikidata.org/entity/Q','')::bigint wikidata_id
    FROM tmp1_jur
  ) t1, (
    SELECT osm_id as parentid, jurisd_base_id, abbrev as pabbrev FROM optim.jurisdiction WHERE admin_level=2 AND abbrev=$1
  ) t2;
-----
DELETE FROM tmp1_jur; COPY tmp1_jur FROM '/tmp/pg_io/wdquery-CL.csv' CSV HEADER;
 EXECUTE tmp1_ins_select('CL');
DELETE FROM tmp1_jur; COPY tmp1_jur FROM '/tmp/pg_io/wdquery-CO.csv' CSV HEADER;
 EXECUTE tmp1_ins_select('CO');
DELETE FROM tmp1_jur; COPY tmp1_jur FROM '/tmp/pg_io/wdquery-EC.csv' CSV HEADER;
 EXECUTE tmp1_ins_select('EC');
DELETE FROM tmp1_jur; COPY tmp1_jur FROM '/tmp/pg_io/wdquery-PE.csv' CSV HEADER;
 EXECUTE tmp1_ins_select('PE');  -- duplicacao do CAL, Provincia constitucional del Callao
DELETE FROM tmp1_jur; COPY tmp1_jur FROM '/tmp/pg_io/wdquery-VE.csv' CSV HEADER;
 EXECUTE tmp1_ins_select('VE');
```

## Verificação SQL

```sql
WITH RECURSIVE rec_ids AS (
   SELECT osm_id FROM optim.jurisdiction
     WHERE admin_level=2 AND abbrev IN ('BR','CL','CO','EC','PE','VE')
   UNION ALL
   SELECT sa.osm_id
    FROM optim.jurisdiction AS sa
    JOIN rec_ids ON rec_ids.osm_id = sa. parent_id
)
SELECT isolabel_ext,  osm_id, abbrev, name, name_en, parent_id, lexlabel, wikidata_id, jurisd_base_id, jurisd_local_id, admin_level
FROM optim.jurisdiction
WHERE osm_id IN (SELECT osm_id FROM rec_ids) order by 1;
```

Ver `make jurisdiction_iso_run` em https://github.com/AddressForAll/digital-preservation/blob/master/src/makefile 

## Verificação das fontes do OSM
* CL: ...
* CO: https://data.humdata.org/dataset/colombia-administrative-boundaries-levels-0-3/resource/2a98acd7-6a3f-4deb-9f1b-e00d8d4c709d


## Lembretes
* https://www.wikidata.org/wiki/Wikidata:Map_data
* lang oficial ou mais usada da região https://www.wikidata.org/wiki/Property:P2936
* area https://www.wikidata.org/wiki/Property:P2046
* https://www.wikidata.org/wiki/Property:P8119
* locator https://www.wikidata.org/wiki/Property:P242

## NEWS

```sql
UPDATE optim.jurisdiction set info=COALESCE(info,'{}'::jsonb)|| jsonb_build_object('wikidataid_admin4prop','P6929')
  WHERE admin_level=2 AND jurisd_base_id>0 and abbrev='CL';
UPDATE optim.jurisdiction set info=COALESCE(info,'{}'::jsonb)|| jsonb_build_object('wikidataid_admin4prop','P844')
  WHERE admin_level=2 AND jurisd_base_id>0 and abbrev='PE';
-- Brasil só tem municipal , https://www.wikidata.org/wiki/Property:P1585

SELECT volat_file_write(  '/tmp/pg_io/test.sh', string_agg(sh_line,E'\n') ) as sh_file_write_msg
FROM (
 SELECT format(
   E'python3 /opt/gits/_dgp/digital-preservation/src/run_mustache.py --json_inline=\'{"code":"%s","country_wd_id":"Q%s","name":"%s"%s}\' -t /opt/gits/_dgp/digital-preservation/src/jurisdiction/getWikidata.mustache >> getWikidata.sh',
   abbrev, wikidata_id, name_en, 
   CASE WHEN info?'wikidataid_admin4prop' THEN ',"local_prop":"P'|| (info->>'wikidataid_admin4prop')  ||'"' ELSE '' END 
 ) AS sh_line
 FROM optim.jurisdiction
 WHERE admin_level=2 AND jurisd_base_id>0
 ORDER BY abbrev
) t;
-- sh /tmp/pg_io/test.sh

-- depois `mkdir /tmp/pg_io/jurisdictions/; chmod 777 /tmp/pg_io/jurisdictions/` 
-- para cada um criar
WITH t AS (
   SELECT osm_id, isolabel_ext
   FROM optim.jurisdiction
   WHERE admin_level=2 AND isolabel_ext IN ('BR','CL','CO','EC','PE','VE')
)
 SELECT copy_csv(
   '/tmp/pg_io/jurisdictions/'|| lower(isolabel_ext) ||'-jurisdictionLevel4.csv',
   $$
   SELECT osm_id, parent_id, jurisd_base_id, jurisd_local_id,
       name, name_en, parent_abbrev, abbrev, wikidata_id,
       lexlabel, isolabel_ext, ddd as phone_prefix, info
   FROM optim.jurisdiction 
   WHERE parent_id=$$|| osm_id ||$$ AND admin_level=4
   $$ 
) FROM t;
```
Finalização:
```sh
git clone http://git.AddressForAll.org/digital-preservation-VE.git
mkdir -p /opt/gits/_dgp/digital-preservation-VE/data
mkdir -p /opt/gits/_dgp/digital-preservation-VE/data/in
cp  /tmp/pg_io/jurisdictions/ve-jurisdictionLevel4.csv /opt/gits/_dgp/digital-preservation-VE/data/in
cd /opt/gits/_dgp/digital-preservation-VE
git pull
git commit -m "add jurisdictions level-4"
git push


git clone http://git.AddressForAll.org/digital-preservation-CL.git
mkdir -p /opt/gits/_dgp/digital-preservation-CL/data
mkdir -p /opt/gits/_dgp/digital-preservation-CL/data/in
cp  /tmp/pg_io/jurisdictions/cl-jurisdictionLevel4.csv /opt/gits/_dgp/digital-preservation-CL/data/in
cd /opt/gits/_dgp/digital-preservation-CL
git status
git commit -m "typo"
git push

# ...
```

