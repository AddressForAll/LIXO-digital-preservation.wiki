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

Na Wikidata os *códigos ISO 3166-2* são expressos pela propriedade [P300](https://www.wikidata.org/wiki/Property:P300). Tomando como referência o Brasil, os metadados mínimos para uma subdivisão ISO de primeiro nível.
 
* [query CL](https://query.wikidata.org/#%23Regions%20of%20Chile%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%20%0A%20%20%20%20%20%20%20%28MIN%28%3Fcutcode%29%20as%20%3Flocal_id%29%20%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%20%28%27%27%20as%20%3Fldc%29%20%0AWHERE%20%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ298%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,local_id,osmId_min <br/>revisado. Local_id é CUT.

* [query CO](https://query.wikidata.org/#%23Regions%20of%20Colombia%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ739%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP1705%20%3FnativeName.%7D%0A%20%20%23SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22es%22.%20%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,osmId_min<br/>revisado, nao tem local_id

* [query EC](https://query.wikidata.org/#%23Regions%20of%20Ecuador%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%20%28MIN%28%3FLDCode%29%20as%20%3Fldc%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ736%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP473%20%3FLDCode.%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,osmId_min,ldc<br/>revisado, tem postal code hierarquisado (P281), tem LDC (P473),  não tem local_id.

* [query PE](https://query.wikidata.org/#%23Regions%20of%20Peru%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3Flocode%29%20as%20%3Flocal_id%29%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ419%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP844%20%3Flocode%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP473%20%3FLDCode.%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,local_id,osmId_min <br/> revisado. tem [código UBIGEO](https://es.wikipedia.org/wiki/Ubigeo)  (propriedade Wikidata P844), aparenmente mantido pela INEI, tem alguns LDCs.

* [query VE](https://query.wikidata.org/#%23Regions%20of%20Venezuela%20%0ASELECT%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0AWHERE%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ717%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP844%20%3Flocode%20.%7D%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_en%20filter%20%28lang%28%3Flabel_en%29%20%3D%20%22en%22%29.%0A%20%20%3Fitem%20rdfs%3Alabel%20%3Flabel_es%20filter%20%28lang%28%3Flabel_es%29%20%3D%20%22es%22%29.%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP473%20%3FLDCode.%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3Flabel_en%20%3Flabel_es%0AORDER%20BY%20%3Fcode%0A) - code,item,label_en,label_es,osmId_min<br/> revisado. nao tem local_id

Exportação: 

1. Exportando como CSV, arquivos CL-wdquery.csv  CO-wdquery.csv  EC-wdquery.csv  PE-wdquery.csv  VE-wdquery.csv.
2. SQL Load: 
```sql
CREATE TABLE tmp1_jur (
   code text,item text,label_en text,label_es text, local_id bigint, osmId_min bigint
);
CREATE TABLE tmp2_jur (
   code text,item text,label_en text,label_es text,osmId_min bigint
);
CREATE TABLE tmp3_jur (
   code text,item text,label_en text,label_es text,osmId_min bigint
);
DELETE FROM tmp1_jur;
COPY tmp1_jur FROM '/tmp/pg_io/CL-wdquery.csv' CSV HEADER;
DELETE FROM tmp2_jur;
COPY tmp2_jur FROM '/tmp/pg_io/CO-wdquery.csv' CSV HEADER;
----
INSERT INTO optim.jurisdiction (
   osm_id, jurisd_base_id, jurisd_local_id, name, parent_abbrev, abbrev, wikidata_id, lexlabel,
   isolabel_ext, ddd, info,admin_level,parent_id, name_en
   )
   code ,item ,label_en ,label_es , local_id , osmId_min 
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
) t;

```

## Verificação das fontes do OSM
* CL: ...
* CO: https://data.humdata.org/dataset/colombia-administrative-boundaries-levels-0-3/resource/2a98acd7-6a3f-4deb-9f1b-e00d8d4c709d


## Lembretes
* https://www.wikidata.org/wiki/Wikidata:Map_data
* lang oficial ou mais usada da região https://www.wikidata.org/wiki/Property:P2936
* area https://www.wikidata.org/wiki/Property:P2046
* https://www.wikidata.org/wiki/Property:P8119
* locator https://www.wikidata.org/wiki/Property:P242

