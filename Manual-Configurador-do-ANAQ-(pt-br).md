# DOCUMENTAÇÃO ANAQ_CONFIG.INI

1. [Objetivo](#objetivo)
2. [Parâmetros](#parametros)
   * [Seção ANAQ](#secao_anaq)
   * [Seção Pastas](#secao_pastas)
   * [Seção Config ANAQ](#secao_config_analise)
   * [Seção Log](#secao_log)
   * [Seção Comunicação](#secao_comunicacao)
   * [Seção Pós Processamento](#secao_pos_processamento)
   * [Seção Localização](#secao_local)


<a name="objetivo"></a>
## Objetivo
O arquivo ANAQ_CONFIG.ini é um arquivo contido na pasta de instalação do ANAQ (por padrão, C:\ANAQ\) e visa conter os parâmetros de configuração operacional deste. Alguns destes parâmetros poderão ser migrados para dentro da configuração contida no banco de dados, enquanto que outros permanecerão nele para não misturar funcionalidades operacionais do programa com as do sistema. Esta documentação visa enumerar os possíveis parâmetros que podem ser configurados na última versão do ANAQ e a forma própria para especificá-los. A configuração possui uma série de valores padrão que são utilizados no caso de um parâmetro não estar expressamente especificado no arquivo e estes também estarão descritos abaixo.
	A disposição geral do arquivo se dá conforme o padrão de arquivos INI, que é um padrão informal para agrupar e especificar parâmetros. Para maiores informações sobre o padrão, consulte o seguinte link: http://pt.wikipedia.org/wiki/INI_%28formato_de_arquivo%29. Seguindo este padrão, os parâmetros estarão agrupados por seções, sendo cada parâmetro caracterizado por uma chave identificadora e o seu valor propriamente dito. Se um parâmetro não está especificado no arquivo, seu valor padrão é utilizado.

<a name="parametros"></a>
## Parâmetros
<a name="secao_anaq"></a>
### Seção ANAQ
**Chave**: nome do analisador.
* **Descrição**: Nome do ANAQ. Deve corresponder ao nome do analisador correspondente na tabela do banco de dados. Só irá processar os equipamentos associados a este analisador.
* **Possíveis valores**: Nome do analisador exatamente como está configurado no MDM
* **Valor padrão**: “ANAQ”.
**Chave**: modelo de dados
* **Descrição**: Modelo de dados de persistência a ser usado. Deve ser selecionado entre os modelos de persistência já implementados no ANAQ. Usar qualquer valor diferente destes resulta em erro na inicialização.
* **Possíveis valores**: "SQLSERVER_MDM2.8.5" ou "ORACLE_MDM2.8.5”.
* **Valor padrão**: "SQLSERVER_MDM2.8.5"

<a name="secao_pastas"></a>
### Seção PASTAS
**Chave**: driver
* Descrição: Caminho em disco absoluto para a pasta onde estão localizados os plug-ins de driver de aquisição do ANAQ.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ\Plugins\Driver\”

**Chave**: teste
* Descrição: Caminho em disco absoluto para a pasta onde estão localizados os plug-ins de teste do ANAQ.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ\Plugins\Teste\”

**Chave**: validacao
* Descrição: Caminho em disco absoluto para a pasta onde estão localizados os plug-ins de validação do ANAQ.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ\Plugins\Validacao\”

**Chave**: virtualizacao
* Descrição: Caminho em disco absoluto para a pasta onde estão localizados os plug-ins de virtualização do ANAQ.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ\Plugins\Virtualizacao\”

**Chave**: registros
* Descrição: Caminho em disco absoluto para a pasta onde serão salvos registros que falharam na hora de serem salvos usando o modelo de persistência
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ\Temp\”

**Chave**: dadosPersistentes
* Descrição: Caminho em disco absoluto para a pasta onde serão salvos os estados que devem ser persistidos entre reinícios do ANAQ.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ\Temp\”

<a name="secao_config_analise"></a>
### Seção CONFIG_ANALISE
**Chave**: numRefCarregadas
* Descrição: Número máximo de referências que podem ficar simultaneamente carregadas na memória do ANAQ para a análise. Quando uma nova referência deve ser carregada quando o número máximo já foi carregado, a referência que tem mais tempo desde sua última utilização é descartada.
* Possíveis valores: Número inteiros maiores que zero
* Valor padrão: 20

**Chave**: workersAquisicao
* Descrição: Define o número de processos paralelos que executam durante o loop de aquisição. Mais processos paralelos podem aproveitar múltiplos cores em um processador, mas consomem mais memória.
* Possíveis valores: Número inteiros maiores que zero
* Valor padrão: Total de cores disponíveis ao sistema operacional

**Chave**: workersAnalise
* Descrição: Define o número de processos paralelos que executam durante o loop de análise. Mais processos paralelos podem aproveitar múltiplos cores em um processador, mas consomem mais memória.
* Possíveis valores: Número inteiros maiores que zero
* Valor padrão: Total de cores disponíveis ao sistema operacional

**Chave**: numHistoricoEstabilidade
* Descrição: Define o número de amostras anteriores utilizadas para calcular o valor médio do ponto de operação. A verificação de tolerância para determinar estabilidade do equipamento compara a medição atual com esta média. Se ocorrem variações lentas no ponto de operação, é necessário aumentar este valor para detectar variação.
* Possíveis valores: Número inteiros maiores que zero
* Valor padrão: 20

**Chave**: analiseTransiente
* Descrição: Habilita ou desabilita análises utilizando testes absolutos (sem o uso de referência) quando o equipamento está em estado indefinido ou transiente. 
* Possíveis valores: “True”- ativa análise transiente “False” - desativa análise transiente
* Valor padrão: “False”

**Chave**: tempoLimiteEstabilizacao
* Descrição: Define o tempo (em segundos) máximo para se aguardar a estabilização do equipamento, evitando esperas excessivas.
* Possíveis valores: Números inteiros maiores que zero
Valor padrão: 7200

<a name="secao_log"></a>
### Seção LOG
**Chave**: arquivoLog
* Descrição: Caminho absoluto para o arquivo de log que será utilizado para registrar as ações do ANAQ.  
* Possíveis valores: Caminhos de disco completos
* Valor padrão: “C:\ANAQ\log.txt”

**Chave**: maxBytesLog
* Descrição: Define o número de bytes que o arquivo de log pode possuir. Assim que este ultrapassar este valor, é feito um backup e o original é limpo.  O arquivo de backup passa a possuir o mesmo nome do original, mas usando a extensão “.bkp”. 
* Possíveis valores: Número inteiros maiores que zero
* Valor padrão: 10000000

**Chave**: nivelDebug
* Descrição: Define a quantidade de informação de debug que será gerada para o log.
* Possíveis valores: Número inteiros maiores que zero
* Valor padrão: 0

**Chave**: pasta de log de dados
* Descrição: pasta que serpa armazenado os arquivos de log de dados.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ2017\LOG de Dados”

**Chave**: intervalo entre medições (segundos)
* Descrição: intervalo entre criação de logs.
* Possíveis valores: números inteiros maiores que zero.
* Valor padrão: “21600”

**Chave**: habilitado
* Descrição: habilita ou desabilita a funcionalidade de log de dados.
* Possíveis valores: “True”- habilita a funcionalidade. “False” - desabilita a funcionalidade.
* Valor padrão: “False”

<a name="secao_comunicacao"></a>
### Seção COMUNICACAO
**Chave**: portaWS
* Descrição: Porta de comunicação que o ANAQ irá escutar para se comunicar com os Web Services.   
* Possíveis valores: Números inteiros de 1024 a 65535
* Valor padrão: 6253

**Chave**: numConexoesSinais
* Descrição: Número máximo permitido de conexões simultâneas para envio de sinais.
* Possíveis valores: Números inteiros positivos maiores que zero
* Valor padrão: 10

<a name="secao_pos_processamento"></a>
### Seção POS_PROCESSAMENTO
**Chave**: alarmaRegistra
* Descrição: Controla a ativação do módulo de pós-processamento responsável por criar registros baseando-se no critério de existirem alarmes resultantes da análise. Este é um módulo padrão para o MDM e deve estar sempre ativado para o funcionamento adequado do sistema.   
* Possíveis valores: “True”- ativa o módulo. “False” - desativa o módulo.
* Valor padrão: “True”

**Chave**: modbusSlave
* Descrição: Controla a ativação do módulo de pós-processamento responsável disponibilizar os dados da análise na forma de um Modbus Slave. Os dados que deverão ser disponibilizados deverão estar especificados no arquivo “Modbus_Slave.csv”. Ver o documento de referência dos módulos de pós-processamento para maiores informações
* Possíveis valores: “True”- ativa o módulo. “False” - desativa o módulo.
* Valor padrão: “False”

**Chave**: trigger
* Descrição: Controla a ativação do módulo de pós-processamento responsável por realizar gravações de registros de trigger, baseando-se no arquivo de configuração “Trigger.xml”, que deve estar localizado na pasta de configuração do ANAQ.
* Possíveis valores: “True”- ativa o módulo. “False” - desativa o módulo.
* Valor padrão: “False”

<a name="secao_local"></a>
### Seção LOCAL
**Chave**: lang
* Descrição: Define a linguagem a ser utilizada para as mensagens de log do ANAQ
* Possíveis valores: “pt-br” - Português ,”en-us” - Inglês
* Valor padrão: “pt-br”

### Seção SINC. REGISTRO
**Chave**: Habilitado
* Descrição: habilita ou desabilita a funcionalidade de sincronização de registros da pasta de armazenagem de registros com o banco.
* Possíveis valores: “True”- ativa a sincronização de registros “False” - desativa a sincronização de registros
Valor padrão: “False”

**Chave**: manter cópias
* Descrição: habilita ou desabilita a funcionalidade de manter cópias dos registros sincronizados com o banco em uma pasta determinada pelo usuário.
* Possíveis valores: “True”- ativa as cópias dos registros “False” - desativa  as cópias dos registros
Valor padrão: “False”

**Chave**: pasta de cópias de registros
* Descrição: pasta na qual serão armazenadas as cópias dos registros após serem sincronizados, caso o serviço seja habilitado.
* Possíveis valores: Caminhos de disco completos.
* Valor padrão: “C:\ANAQ2017\Dump”

**Chave**: tempo de varredura
* Descrição: marca o intervalo de tempo que a pasta de registros será sincronizada com o banco.
* Possíveis valores: Número inteiros maiores que zero.
* Valor padrão: “60000”

