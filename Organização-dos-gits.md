Como estão organizados os repositórios git do **projeto Digital Preservation** dos seus projetos-usuários.


## Status corrente

Em março de 2021 os seguintes repositórios encontram-se *em uso* ou *em preparação* conforme metas e especificações:

Preparado | Em uso | Inicio uso | Link `git.AddressForAll.org` | Descrição
-------------|--------|------------|-------|----
75%          |50%     | 2020-12    | [/digital-preservation](http://git.AddressForAll.org/digital-preservation)| Metadados gerais da definição dos projetos e jurisdições.
75%          |25%     | -    | [/digital-preservation-BR](http://git.AddressForAll.org/digital-preservation-BR)| metadados da jurisdição Brasil
25%          |5%     | -    | [/digital-preservation-CL](http://git.AddressForAll.org/digital-preservation-CL)| metadados da jurisdição Chile
25%          |5%     | -    | [/digital-preservation-CO](http://git.AddressForAll.org/digital-preservation-CO)| metadados da jurisdição Colômbia
25%          |5%     | -    | [/digital-preservation-EC](http://git.AddressForAll.org/digital-preservation-EC)| metadados da jurisdição Equador
25%          |5%     | -    | [/digital-preservation-PE](http://git.AddressForAll.org/digital-preservation-PE)| metadados da jurisdição Peru
25%          |5%     | -    | [/digital-preservation-VE](http://git.AddressForAll.org/digital-preservation-VE)| metadados da jurisdição Venezuela
25%          |0%     | -    | [/in-BR2020](http://git.AddressForAll.org/in-BR2020)| inputs de dados do Brasil preservados a partir de 2020 
25%          |0%     | -    | [/out-A4A-BR2021](http://git.AddressForAll.org/out-A4A-BR2021)| ouput dos dados consolidados do projeto AddressForAll (A4A) com inicio em 2021.
... |...|...|...|...


## ESPECIFICAÇÃO

### Organização geral

Apenas dados necessários para o controle da distribuição entre os diversos gits.

* http://git.AddressForAll.org/digital-preservation - Contém os metadados gerais (descritores de países e dos projetos). <br/>. Exemplo: dados gerais de [jurisdiction.csv](http://git.AddressForAll.org/digital-preservation/blob/master/data/jurisdiction.csv) e [project.csv](http://git.AddressForAll.org/digital-preservation/blob/master/data/project.csv).

### Organização por país
Nomes de *git* conforme os códigos ISO2 de cada país e status na listagem principal de  [jurisdiction.csv](http://git.AddressForAll.org/digital-preservation/blob/master/data/jurisdiction.csv). Os nomes de projeto seguem as regras de abreviação convencionadas nos *makefiles* de reprodução dos dados preservados.

* `http://git.AddressForAll.org/digital-preservation-{country}` - Armazena **apenas metadados** da preservação digital do país. <br/>Exemplo: http://git.AddressForAll.org/digital-preservation-BR 

* `http://git.AddressForAll.org/in-{country}{year}` - Armazena dados de *input* de um país (`country`), conforme ano dos pacotes recebidos dos doadores (`year`), distinto do ano de outros *git*s. Por *input* entende-se o "as is" cedido pelo doador, sem correções, apenas "normalização de entrada". Pode no futuro ser desmembrado, se exceder o limite de host do *git*.<br/>Exemplo: http://git.AddressForAll.org/in-BR2020 tem dados do Brasil, de 2020 e 2021.

* `http://git.AddressForAll.org/out-{project}-{country}{year}` - Armazena dados de *output* de um país (`country`) no escopo de um projeto (`project`), conforme ano da primeira entrega estável (`year`). Por *output* entende-se o dado consolidado e no formato convencionado. Pode no futuro ser desmembrado se exceder o limite de host do *git*. O *git* preserva internamente duas ou mais versões estáveis de consolidação, mas sempre fechando na versão mais recente. <br/>Exemplo: http://git.AddressForAll.org/out-A4A-BR2021 tem dados do Brasil, consolidados de 2020. 
