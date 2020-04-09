# DOCUMENTAÇÃO ANAQ_CONFIG.INI

## Objetivo
O arquivo ANAQ_CONFIG.ini é um arquivo contido na pasta de instalação do ANAQ (por padrão, C:\ANAQ\) e visa conter os parâmetros de configuração operacional deste. Alguns destes parâmetros poderão ser migrados para dentro da configuração contida no banco de dados, enquanto que outros permanecerão nele para não misturar funcionalidades operacionais do programa com as do sistema. Esta documentação visa enumerar os possíveis parâmetros que podem ser configurados na última versão do ANAQ e a forma própria para especificá-los. A configuração possui uma série de valores padrão que são utilizados no caso de um parâmetro não estar expressamente especificado no arquivo e estes também estarão descritos abaixo.
	A disposição geral do arquivo se dá conforme o padrão de arquivos INI, que é um padrão informal para agrupar e especificar parâmetros. Para maiores informações sobre o padrão, consulte o seguinte link: http://pt.wikipedia.org/wiki/INI_%28formato_de_arquivo%29. Seguindo este padrão, os parâmetros estarão agrupados por seções, sendo cada parâmetro caracterizado por uma chave identificadora e o seu valor propriamente dito. Se um parâmetro não está especificado no arquivo, seu valor padrão é utilizado.

## Parâmetros
### Seção ANAQ
**Chave**: nome do analisador.
**Descrição**: Nome do ANAQ. Deve corresponder ao nome do analisador correspondente na tabela do banco de dados. Só irá processar os equipamentos associados a este analisador.
**Possíveis valores**: Nome do analisador exatamente como está configurado no MDM
**Valor padrão**: “ANAQ”
