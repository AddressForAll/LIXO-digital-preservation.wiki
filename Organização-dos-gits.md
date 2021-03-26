Como estão organizados os repositórios git do projeto Digital Preservation e qual a sua relação com os demais projetos.

## Organização geral

Apenas dados necessários para o controle da distribuição entre os diversos gits.

* http://git.AddressForAll.org/digital-preservation - Contém os metadados gerais (descritores de países e dos projetos). <br/>. Exemplo: dados gerais de [jurisdiction.csv](http://git.AddressForAll.org/digital-preservation/blob/master/data/jurisdiction.csv) e [project.csv](http://git.AddressForAll.org/digital-preservation/blob/master/data/project.csv).

## Organização por país
Nomes de *git* conforme os códigos ISO2 de cada país e status na listagem principal de  [jurisdiction.csv](http://git.AddressForAll.org/digital-preservation/blob/master/data/jurisdiction.csv). Os nomes de projeto seguem as regras de abreviação convencionadas nos *makefiles* de reprodução dos dados preservados.

* `http://git.AddressForAll.org/in-{country}{year}` - Armazena dados de *input* de um país (`country`), conforme ano dos pacotes recebidos dos doadores (`year`), distinto do ano de outros *git*s. Por *input* entende-se o "as is" cedido pelo doador, sem correções, apenas "normalização de entrada". Pode no futuro ser desmembrado, se exceder o limite de host do *git*.<br/>Exemplo: http://git.AddressForAll.org/in-BR2020 tem dados do Brasil, de 2020 e 2021.

* `http://git.AddressForAll.org/out-{country}{year}` - Armazena dados de *output* de um país (`country`), conforme ano da primeira entrega estável (`year`). Por *output* entende-se o dado consolidado e no formato convencionado. Pode no futuro ser desmembrado se exceder o limite de host do *git*. O *git* preserva internamente duas ou mais versões estáveis de consolidação, mas sempre fechando na versão mais recente. <br/>Exemplo: http://git.AddressForAll.org/out-BR2020 tem dados do Brasil, consolidados de 2020. 

