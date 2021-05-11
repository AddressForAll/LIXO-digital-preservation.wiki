Lembretes:
* ver também [[makefile generator]]
* https://github.com/AddressForAll/digital-preservation-BR/blob/master/data/in/RS/PortoAlegre/_pk027/makefile
* https://github.com/AddressForAll/WS/wiki/exemplo-1-de-Makefile,-endere%C3%A7os-de-BH

## Decisões de projeto

Decisão e justificativas (quando mais de uma supor  ordem de relevância):

1. **usar YAML no lugar de JSON**: o padrão ainda é JSON, mas como são equivalentes (e intercambiáveis no Mustache) podemos adotar; o arquivo de configuração precisa ser muito claro para todos, e esse "todos" do nosso público-alvo não é composto só de *nerds* (ver como [fica horrivel o JSON para não-nerds](https://github.com/openaddresses/openaddresses/blob/master/sources/de/berlin.json)); dois arquivos YAML podem ser facilmente concatenados pelo *bash* (comando `cat a b` universal do Unix) ao contrário do JSON. 

2. **usar commom.yaml**: as configurações default podem vir a ser modificadas no futuro, importante que esta modificação não provoque impacto. Por ser YAML podemos simplesmente concatenar o *commom* com o local.

3. **os arquivos YAML e Mustache são locais do país**:  a cada repositório de jurisdição (por exemplo [git.addressforall.org/digital-preservation-BR](http://git.addressforall.org/digital-preservation-BR)) criar a pasta `/src/maketemplates` para armazenar seus *makerefs*. 

4. O arquivo **`commom.yaml` precisa ser o mesmo para todos** os países: manter uma cópia principal de modelo em [git.addressforall.org/digital-preservation](http://git.addressforall.org/digital-preservation).

5. O **versionamento** de *makefiles* e seus originadores (YAML e Mustache) é **controlado implicitamente pelo *git***: não haverão rótulos de versionamento exceto por ocasião de quebra de compatibilidade (regra abaixo do acréscimo de letra). A cada modificação de lógica é preciso realizar testes de regressão, integrais ou por amostragem, conforme o impacto esperado.

6. Controle de **nome, identificação e link nos templates**: todos os nomes de arquivo seguem o URI-template `/src/maketemplates/make_ref{pkid}{versao}.mustache.mk`, onde `pkid` é o número do pacote usado como referência (primeira vez onde o template foi usado) e a `versao`  é a letra "a" ou sequência ("b", "c", ...) referente a um novo template que foi meramente inspirado no de mesmo nome, mas não guarda compatibilidade e portanto não substitui o anterior. Ambos devem ser preservados: no caso de um único usuário já sincornizado, não há motivo para criar um novo, fica armazenado no *git* como correção de *bug* estrutural. <br/>Os templates em futuras versões poderão ser otimizados por includes de fragmentos comuns.

7. o **JSON-schema do input** é **definido pelo template**: apesar do ideal é termos uma certa padronização, ela só vai se consolidar com o tempo, depois de diversos exemplos. Independente disso **o identificador de JSON-schema é o identificador do primeiro template a utiliza-lo**. Com o tempo, depois que estabilizarem, citar ID de JSON-schema nos templates para melhor controle.

Algumas referências utilizadas para a decisão de projeto:
* openaddresses:
  - Guia geral em https://github.com/openaddresses/openaddresses/blob/master/CONTRIBUTING.md
  - JSON-schema em https://github.com/openaddresses/openaddresses/blob/master/schema/source_schema.json

* openaddresses com dados de endereço da Alemanha:
  - https://github.com/openaddresses/openaddresses/blob/master/sources/de/berlin.json
  - https://github.com/openaddresses/openaddresses/blob/master/sources/de/nw/city_of_cologne.json

## Guia

* Você pode rodar o **_make_ localmente**, com clones git na sua máquina, simulando o processo de recuperação do download e reprodução da geração dos dados filtrados.... Ou rodar o **_make_ no servidor**, já para traduzir (ou gerar) e testar o README.

* O `make` precisa rodar sob o path da pasta dos metadados de preservação. Por exemplo para o *pack027* de Porto Alegre use `cd digital-preservation-BR/data/in/RS/PortoAlegre/_pk027`.

* Inicie sempre conferindo se tudo atualizado, `make me`.

* Se for fazer alterações no YAML cuidado, veja o guia, bastante sensível a erros de sintaxe ou falhas nos identificadores.

* Para rodar por exemplo a carga do layer *geoaddress* confira o *make target* correspondente. No caso de Porto Alegre seria `make geoaddress-novia`.

* Para rodar com uma base diferente da default, declare `pg_db` na linha de comando do *make*. Por exemplo para trocar para a base *lixo* use `make  pg_db=lixo`

* Para rodar com um path de download dos pacotes diferente, declare `orig` na linha de comando. Por exemplo  `make  orig=/home/MeuNome/Downloads/`.


## RS-PortoAlegre pk27

makefile de referência:
1. testar reescrita para o novo modelo de dados
2. simplificar e gerar por mustache+JSON.

```makefile
## BASIC CONFIGS
pg_io  =/tmp/pg_io
orig   =/var/www/preserv.addressforall.org/download
pg_uri =postgres://postgres@localhost

## USER CONFIGS
pg_db  =ingest1

## ## ## ## ## ## ##
## THIS_MAKE, _pk027

pkid =27
need_commands   ="7z psql shp2pgsql" # and a prepared database

part1_file      =fbc62efdbd0f16a7db03b5b775c50c9425367a8dee8a85d9b53e4475bbdb99d2.zip
part1a_origname =NRO_IMOVEL
part1a_tabname  =pk027_p1_geoaddress
#part1b_name = outra parte do mesmo zip se existir

part2_file     =258772459588f7941ac6eeda7c6839df02d58741cf6bc3e48825aecd60418251.zip
part2a_origname =Bairros_LC12112_16

part3_file     =c35e3b2825d3da122a74c6c8dd5f3157a3bd6201208d2a6d13dec433a6ded9fc.zip
part3a_origname =EixosLogradouros

## COMPOSED VARS
pg_uri_db   =$(pg_uri)/$(pg_db)
part1_path  =$(orig)/$(part1_file)
part2_path  =$(orig)/$(part2_file)
part3_path  =$(orig)/$(part3_file)

all:
	@echo Favor consultar as opcoes de target. Requer comandos $(need_commands)

## ## ## ## ## ## ## ## ##
## Make targets of the Project AddressForAll:
# based on https://github.com/AddressForAll/digital-preservation/wiki/makefile-generator

geoaddress-novia:
	# pk027_p1 - ETL extrating to PostgreSQL/PostGIS the "geoaddress-novia" datatype (point with house_number but no via name)
	@echo "Creating table ingest.pk027_p1 on PostGIS"
	@whoami
	@echo "Run with tmux and sudo! (DANGER: seems not idempotent on psql)"
	mkdir -p $(pg_io)
	psql $(pg_uri_db) -c "DROP TABLE IF EXISTS $(part1a_tabname) CASCADE; DROP TABLE IF EXISTS ingest.pk027_p1 CASCADE;"
	@tput bold
	@echo Extraindo ....
	@tput sgr0
	cd $(pg_io) ; 7z e -y  $(part1_path) $(part1a_origname).* > /dev/null
	@echo "Conferindo se SRID esta configurado:"
	@( psql $(pg_uri_db) -c "SELECT srid, proj4text FROM spatial_ref_sys where srid=952013" )
	@echo Executando shp2pgsql ...
	@( cd $(pg_io) ; shp2pgsql -s 952013 $(part1a_origname).shp $(part1a_tabname) | psql -q $(pg_uri_db) 2> /dev/null  )
	@echo "Conferira se bate o perfil:  154067 | 112.28 |  0.81 | 12.24 |    11.65"
	psql $(pg_uri_db) -c "SELECT count(*) n, round(max(a),2) a_max, round(min(a),2) a_min, round(avg(a),2) a_avg, round(percentile_disc(0.5) WITHIN GROUP ( ORDER BY a),2) a_median FROM ( select  st_area(geom) a from $(part1a_tabname) ) t"
	psql $(pg_uri_db) -c "CREATE TABLE ingest.pk027_p1 AS select gid, setor, textstring as housenumber, ST_centroid(ST_Transform(geom,4326)) as geom FROM $(part1a_tabname)"
	@echo Limpando...
	rm $(pg_io)/$(part1a_origname).*
	psql $(pg_uri_db) -c "drop table $(part1a_tabname) cascade"
	@echo FIM.

etl_toPgis_eixos:
	@echo "Creating table ingest.pk027_eixo on PostGIS"
	@whoami
	@echo "Run with tmux and sudo! (DANGER: seems not idempotent on psql)"
	mkdir -p $(pg_io)
	@echo psql $(pg_uri_db) -c "drop table if exists ingest1.pk027_eixo cascade;"
	@tput bold
	@echo Extraindo ....
	@tput sgr0
	cd $(pg_io) ; 7z e -y  $(part3_path) $(part3a_origname).* > /dev/null
	@echo "Conferindo se SRID esta configurado:"
	@( psql $(pg_uri_db) -c "SELECT srid, proj4text FROM spatial_ref_sys where srid=952013" )
	@echo Executando shp2pgsql ...
	@( cd $(pg_io) ; shp2pgsql -s 952013 $(part3_path).shp eixos |  psql -q $(pg_uri_db) 2> /dev/null  )
	@echo "Conferira se bate o perfil:  154067 | 112.28 |  0.81 | 12.24 |    11.65"
	psql $(pg_uri_db) -c "SELECT count(*) n, round(max(a),2) a_max, round(min(a),2) a_min, round(avg(a),2) a_avg, round(percentile_disc(0.5) WITHIN GROUP ( ORDER BY a),2) a_median FROM ( select  st_area(geom) a from eixos ) t"
	psql $(pg_uri_db) -c "SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'eixos'"
	psql $(pg_uri_db) -c "CREATE TABLE ingest.pk027_eixos AS select gid, CDIDECAT, NMIDEPRE, NMIDELOG, NMIDEABR, NRIMPINI, NRIMPFIN, NRPARINI, NRPARFIN, ST_centroid(ST_Transform(geom,4326)) as geom FROM eixos"
	@echo Limpando...
	rm $(pg_io)/$(part3a_origname).*
	psql $(pg_uri_db) -c "drop table eixos cascade"
	@echo FIM.


etl_toPgis_bairros:
	@echo "Creating table ingest.pk027_bairros on PostGIS"
	@whoami
	@echo "Run with tmux and sudo! (DANGER: seems not idempotent on psql)"
	mkdir -p $(pg_io)
	@echo psql $(pg_uri_db) -c "drop table if exists ingest.pk027_bairros cascade;"
	@tput bold
	@echo Extraindo ....
	@tput sgr0
	cd $(pg_io) ; 7z e -y  $(part2_path) $(part2a_origname).* > /dev/null
	@echo Executando shp2pgsql ...
	@( cd $(pg_io) ; shp2pgsql -s 952013 $(part2a_origname).shp bairros | psql -q $(pg_uri_db) 2> /dev/null  )
	@echo "Conferira se bate o perfil:  154067 | 112.28 |  0.81 | 12.24 |    11.65"
	psql $(pg_uri_db) -c "SELECT count(*) n, round(max(a),2) a_max, round(min(a),2) a_min, round(avg(a),2) a_avg, round(percentile_disc(0.5) WITHIN GROUP ( ORDER BY a),2) a_median FROM ( select  st_area(geom) a from bairros ) t"
	psql $(pg_uri_db) -c "SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'bairros'"
	psql $(pg_uri_db) -c "CREATE TABLE ingest.pk027_p1 AS select gid, NOME, ST_centroid(ST_Transform(geom,4326)) as geom FROM bairros"
	@echo Limpando...
	rm $(pg_io)/$(part2a_name).*
	psql $(pg_uri_db) -c "drop table $(part1a_tabname) cascade"
	@echo FIM.
```