# Benvindo a ESDWSNforArduino wiki!

## Utilizando as Ações da Tabela de Ações.
Uma vez armazenadas as Ações nas Tabelas de Ação, as mesmas tem identificadores únicos para serem acionadas em momentos específicos (action_ID). Existem três momentos que as ações podem ser acionadas:
* Utilizando um Temporizador: Na Tabela de Temporizadores são armazenados entradas para execução de ações periódicas, ou únicas. Uma entrada nesta tabela permite definir o momento exato (campo t0) que uma ação (campo actionID) será executada e se será executada periodicamente (campos _looping_ e _countdown_). 
* Ao receber um pacote de determinado Fluxo: Ao receber qualquer pacote da rede, a arquitetura o submete a um algoritmo que verifica se o pacote de dados pertence a um dos fluxos identificados pelas entradas da Tabela de Fluxo. Se um pacote é identificado corretamente, a ação registrada (campo actionID) na entrada da Tabela de Fluxo é executada. Estas ações acionadas por recebimento de pacote tem acesso ao pacote e são ações que se referem a este pacote recebido.
* Ao Ler um dado de Sensor: Ao executar a ação de leitura de sensor físico (A_READ_SENSOR), normalmente acionado por temporizador, o algoritmo automaticamente cria um pacote de dados com o valor lido e o submete a Tabela de Fluxo, para que uma ação possa ser definida para o dado lido.

Assim temos dois tipos de ação: Ações acionadas por Temporizador, e ações acionadas por recebimento ou leitura de dados. A seguir vamos indicar as ações projetadas e o que fazem organizadas de acordo com estes tipos. Ações acionadas por temporizador, também podem ser acionadas pela por detecção de pacote na tabela de fluxo, mas o contrário não é verdadeiro, uma vez que são ações que necessitam de um pacote de dados como parâmetro de entrada.

Ações acionadas por recebimento de pacote:
  * A_CHANGE_SINK,   /**> Change the sensors sink */
  Modifica o endereço do "sink" para o qual este nó deverá enviar, o parâmetro userData[0] no pacote recebido determina o novo endereço do sink. Normalmente este pacote é gerado pelo controlador e a tabela de fluxo deve estar configurada no nó para que este ação possa ser acionada.
  * A_ACTIVE_TIMER,   /**> Activate a timer */
  Todos os temporizadores da tabela de Temporizadores possuem um campo para determinar se estão ativos, ou desativados. Esta ação ativa o temporizador, permitindo que a ação que este temporizador está programado para executar seja executada. O parâmetro userData[0] no pacote recebido determina o ID do temporizador a ser ativado.
  * A_DEACTIVE_TIMER, /**> Deactivate a timer */
  Desativa o temporizador determinado, da mesma forma que o A_ACTIVE_TIMER.
  * A_DROP,          /**> Discard the package */
  Descarta o pacote recebido. Acionado quando um fluxo de dado indesejado ou redundante é detectado. 
  * A_RESEND_TO,     /**> Resend the package to the destination address */
  Determina o reenvio do pacote para um novo endereço, determinado pelo campo value1 da entrada da ação.
  * A_SEND_TO_SINK,  /**> Send the package to the sink */
  Cria uma cópia do pacote recebido e o envia para o "sink". O endereço do sink é um campo determinado nas fases iniciais do protocolo e pode ser modificado pela ação A_CHANGE_SINK.
  * A_RETURN_TO_ORIGIN, /**> Return the package to the origim */
  Cria uma cópia do pacote de dados recebido e o envia para o endereço de origem do mesmo. Utilizado para confirmação de recebimento, ou para implementação de protocolo similar a icmp (ping).
  * A_DISPLAY,    /**> Display package Received (for debug)*/
  Apresenta o valor dos campos userData[0] e userData[1] para a interface Serial do nó. Usado para depuração.

Ações acionadas por temporizador
  * A_READ_SENSOR,    /**> Read a sensor and send value to sink */
  O Valor do parâmetro value1 determina o id do sensor na tabela de sensor que deverá ser lido. Na entrada da tabela de sensor será definido o tipo de sensor, o tipo de interface do nó (serial, spi, etc) e quais parâmetros de ligação destas interfaces. Uma vez que o valor do sensor seja lido é criado um pacote de dados com o valor e este é passado para ser avaliado na tabela de fluxo, gerando uma nova ação com o dado obtido.
  * A_READ_SENSOR_AND_SEND_TO, /**> Read a sensor and send value to destination address */
  Similar ao A_READ_SENSOR, porém a ação a ser executado após a leitura do sensor é o envio do dado para o endereço definido pelo parâmetro value2
  * A_SLEEP,        /**> Make the sensor sleep */
  Desliga o rádio transdutor e coloca o nó em modo de espera
  * A_WAKEUP,         /**> Make the sensor wake up */
  Tira o nó do modo de espera
  * A_REPORT,       /**> Send report mensage to controller */
  Envia mensagem de relatório para o controlador. No protótipo implementado foram criadas mensagem de vizinhança e de status de nó
  * A_RECEIVER_ON,   /**> Activate radio receiver */
  Ativa o rádio em modo de recepção
  * A_RECEIVER_OFF,   /**> Deactivate radio receiver */
  Tira o rádio do modo de recepção, desligando-o

Além das ações acima, foram projetadas um conjunto de ações que permitem realizar agregação de dados simples nos nós intermediários da rede. Estas ações são acionadas tanto por temporização (T) ou detecção de fluxo (DF). 

  /** Action for agregations fuctions */
  * A_STORE,          /**> Store the value to flash memory */
  Armazena o valor definido pelo parâmetro value1 do pacote, atualizando os valores de média móvel, máximo e mínimo. (DF)
  * A_RETRIEVE,       /**> Retrieve the value from flash memory */
  Recupera o último valor armazenado com o comando A_STORE. Gera um pacote com o valor recuperado e envia para a tabela de fluxo para determinar o que fará com o mesmo. (T)
  * A_COMPARE,        /**> Compare two values and perform action */
  Compara um valor recebido no pacote recebido com o último valor armazenado pelo comando A_STORE, o parâmetro value1 define o tipo de comparação e a ação definida pelo campo id, armazenado em value2 será a ação a ser executado caso a comparação seja verdadeira. (DF)
  * A_AVERAGE,      /**> Calculates the average of store values */
  Retorna o valor da média móvel dos valores armazenado até o momento. Gera um pacote com o valor recuperado e envia para a tabela de fluxo para determinar o que fará com o mesmo. (T)
  * A_MAX,        /**> Find the highest stored value */
  Retorna o maior valor entre os armazenados até o momento. Gera um pacote com o valor recuperado e envia para a tabela de fluxo para determinar o que fará com o mesmo. (T)
  * A_MIN       /**> Find the lowest stored value */
  Retorna o menor valor entre os armazenados até o momento. Gera um pacote com o valor recuperado e envia para a tabela de fluxo para determinar o que fará com o mesmo. (T)
  * A_STORE_CLEAR,  /**> Clear the store values in flash memory */   
  Limpa os valores previamente armazenados iniciando novo ciclo. (T)

De acordo com as necessidades de uma aplicação outras funções agregativas podem ser implementadas: mediana, desvio padrão, etc.

