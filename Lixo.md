
DELETAR DEPOIS DE CONFERIR

## pg
```sql
create extension pgcrypto;
CREATE or replace FUNCTION sha256(p_bytea bytea) returns text AS $$
    SELECT encode(digest($1, 'sha256'), 'hex')
$$ LANGUAGE SQL IMMUTABLE;

SELECT format(
  'python3 run_mustache.py '
  ||E'--json_inline=\'{"code":"%s","country_wd_id":"Q%s","name":"%s","local_prop":"P6929"}\''
  ||' -t getWikidata.mustache > getWikidata.sh'
FROM optim.jurisdiction
WHERE admin_level=2 AND jurisd_base_id>0
;
```

* sha256_sum(file) = função  para administrar o file_system e eclusa... comparar o tempo de processamento entre o sum usual e o sum postgresl.

* (padronizar agora) Acrescentar em info dos países as osm e wikidata keys (osm/keys potenciais como arrays e suas translations), com os níveis administrativos com respectivas convenções ISO e respectivas convençõs numéricas locais.

* (futuro) Rodar query verificadora no OSM .. e criar XML com apenas relations de admin para servir de base com Wikidata de referêcnia oficial, inclusive das democrias e populações.

## git
```sh
mkdir -p /opt/gits/_dgp/digital-preservation-CO/data
mkdir -p /opt/gits/_dgp/digital-preservation-CO/data/in
cp  /tmp/pg_io/jurisdictions/co-jurisdictionLevel4.csv /opt/gits/_dgp/digital-preservation-CO/data/in
cd /opt/gits/_dgp/digital-preservation-CO
git pull
git status
git add .
git commit -m "add jurisdictions level-4"
git push
```



