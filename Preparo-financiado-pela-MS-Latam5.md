Cinco países eleitos na iniciativa MS-Latam5:

abbrev |jurisd_base_id|name_en|WikidataID
-------|--------------|-----|----
CL|152|Chile|?
CO|170|Colombia|Q739
EC|218|Ecuador|
PE|604|Peru|
VE|862|Venezuela|

## Preparo dos países

Inspeção visual da ISO_3166-2 do país na Wikipedia:

Link | Nome da subdivisão | name_en| Número de itens
-----|--------------------|---------------|-----
[ISO_3166-2:CL](https://en.wikipedia.org/wiki/ISO_3166-2:CL)|[Regiones de Chile](https://es.wikipedia.org/wiki/Regiones_de_Chile)|Regions|16
[ISO_3166-2:CO](https://en.wikipedia.org/wiki/ISO_3166-2:CO)|[Departamentos de Colombia](https://es.wikipedia.org/wiki/Departamentos_de_Colombia)|Departments|32+1
[ISO_3166-2:EC](https://en.wikipedia.org/wiki/ISO_3166-2:EC)|[Provincias de Ecuador](https://es.wikipedia.org/wiki/Provincias_de_Ecuador)|Provinces|24
[ISO_3166-2:PE](https://en.wikipedia.org/wiki/ISO_3166-2:PE)|[Departamentos del Peru](https://es.wikipedia.org/wiki/Departamentos_del_Per%C3%BA)|Regions|25+1
[ISO_3166-2:VE](https://en.wikipedia.org/wiki/ISO_3166-2:VE)|[Estados](https://en.wikipedia.org/wiki/States_of_Venezuela) ou [Entidades federales](https://es.wikipedia.org/wiki/Anexo:Entidades_federales_de_Venezuela) ou [Dependencias federales](https://es.wikipedia.org/wiki/Dependencias_federales_de_Venezuela)|States|23+1+1

Nenhuma delas apresentou risco de ambiguidade com outra denominação ou critério de subdivisão. As ambiguidades terminológicas, como na Venezuela, não afetam os critérios ou metadados adotados. Nem todas as subdivisões correspondem ao conceito de [estados federados](https://es.wikipedia.org/wiki/Estado_federado).

## Importação Wikidata

Na Wikidata os *códigos ISO 3166-2* são expressos pela propriedade [P300](https://www.wikidata.org/wiki/Property:P300). Tomando como referência o Brasil, os metadados mínimos para uma subdivisão ISO de primeiro nível.
 
* [query CL](https://query.wikidata.org/#%23Regions%20of%20Chile%20%0ASELECT%20%3Fcode%20%3Fitem%20%3FitemLabel%20%0A%20%20%20%20%20%20%20%28MIN%28%3Fcutcode%29%20as%20%3Fcut%29%20%0A%20%20%20%20%20%20%20%28MIN%28%3FofficialLab%29%20as%20%3FnativeName%29%20%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%20%28MIN%28%3Ftel%29%20as%20%3Fddd%29%0AWHERE%20%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ298%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP1705%20%3FofficialLab.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP474%20%3Ftel%20.%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%2Ces%22.%20%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3FitemLabel%0AORDER%20BY%20%3Fcode%0A) - falta nome nativo. DDD não faz sentido.

* [query CO](https://query.wikidata.org/#%23Regions%20of%20Chile%20%0ASELECT%20%3Fcode%20%3Fitem%20%3FitemLabel%20%0A%20%20%20%20%20%20%20%23%28MIN%28%3Fcutcode%29%20as%20%3Fcut%29%20%0A%20%20%20%20%20%20%20%28MIN%28%3FofficialLab%29%20as%20%3FnativeName%29%20%0A%20%20%20%20%20%20%20%28MIN%28%3FosmId%29%20as%20%3FosmId_min%29%0A%20%20%20%20%20%20%20%23%28MIN%28%3Ftel%29%20as%20%3Fddd%29%0AWHERE%20%0A%7B%0A%20%20%3Fitem%20wdt%3AP300%20%3Fcode.%0A%20%20%3Fitem%20wdt%3AP17%20wd%3AQ739%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP6929%20%3Fcutcode.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP1705%20%3FofficialLab.%7D%0A%20%20OPTIONAL%7B%3Fitem%20wdt%3AP402%20%3FosmId%20.%7D%0A%20%20%23OPTIONAL%7B%3Fitem%20wdt%3AP474%20%3Ftel%20.%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22en%2Ces%22.%20%7D%0A%7D%0AGROUP%20BY%20%3Fcode%20%3Fitem%20%3FitemLabel%0AORDER%20BY%20%3Fcode%0A) - faltam alguns nomes nativos

* ...

## Lembretes
* https://www.wikidata.org/wiki/Wikidata:Map_data
* lang oficial ou mais usada da região https://www.wikidata.org/wiki/Property:P2936
* area https://www.wikidata.org/wiki/Property:P2046
* https://www.wikidata.org/wiki/Property:P8119
