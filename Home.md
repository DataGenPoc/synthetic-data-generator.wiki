# Base de conhecimento da POC

Com o intuito de manter a transparência do processo e gerar uma base de conhecimento, estaremos compartilhando informações sobre a POC, incluindo as dúvidas que estamos recebendo, assim como nossas respostas, sem qualquer identificação dos autores.
Estaremos atualizando essa página durante todo o processo da POC.

## Informações importantes


* **Nos informem o quanto antes os dados de acesso via SSH das máquinas virtuais para realizarmos o acompanhamento.**

* Recomendamos que mantenham o watch no repositório, caso alguma correção no gerador seja necessária, ter o watch ativo permite acompanhar as alterações realizadas de forma mais eficiente.

* Para a apresentação pedimos que informem a composição do time que atendeu a POC, assim como o esforço necessário (horas).

* Pedimos também que informem a data/hora em que começaram efetivamente a leitura dos dados do docker, e quantos dados foram consumidos.

* Estaremos divulgando posteriormente mais informações sobre as apresentações e sobre o teste de latência


## Dúvidas recebidas


**Entendo que vamos ter que consumir esses dados com as ferramentas da nosso ambiente, a partir do MongoDB , PostgreSQL e Kafka.  É isto mesmo né?**

Sim, isso mesmo. Entenda que o docker funciona como um data source e a tarefa de vocês é consumir esses dados e mostrar todo o processo de ingestão, analytics e visulização, conforme descrito no documento de apresentação

**O Kafka vai ficar gerando stream sempre durante o processo ?**

Sim, vai estar disponibilizando 5 registros por segundo indefinidamente enquanto a maquina virtual estiver em execução

**Existe alguma forma de acompanharmos via log para o andamento ?**

Podem acompanhar o log do container: data-generator-publisher  “Docker logs data-generator-publisher”

**Qual a expectativa de volume de dados gerados em uma semana em GB ?**

Melhor caso: 1 GB de dados gerados, depende da data/hora em que o docker iniciou a execução

**O processamento do MongoDB deverá ser em batch ou streaming?**

Será batch. Após a leitura dos registros batch, a base de dados do MongoDB não será mais atualizada.

**O banco de dados Postgresql atual tem suporte à WAL (write-ahead logging)?**

Sim, o docker está utilizando a versão 10.3 do PostgreSQL, e está com as configurações default, isso inclui as configurações do WAL. 

**Outra duvida, no _software A_, tem como deixar instalado o _software B_? (os nomes dos softwares foram omitidos)**

Desculpe, mas não podemos modificar o docker adicionando novos elementos.
Como temos diversas empresas atuando na POC, temos que ser justos com todas. Instalar um novo software poderia dar vantagem competitiva para uma empresa sobre outras, já que cada empresa está criando as suas proprias estratégias para atender aos requisitos.
Outro ponto é que instalar um novo software iria provocar uma nova homologação e abrir margem para cada empresa solicitar uma nova modificação. E isso iria prejudicar os prazos da POC.
Estamos disponiveis para corrigir bugs e dar as orientações necessárias, mas infelizmente não podemos modificar o docker. 

**Outra pergunta, qual tipo de análise deve ser feito sobre o stream? Tinha algum escopo definido?**

Não definimos escopo, as empresas estão livres para criar as analises que acharem mais interessantes.

## Changes

- Quarta feira, dia 12/12/2018 13:30 PM

* Possibilidade de configuração sobre o que é executado ao startar aplicação, via variáveis de ambiente. 
 Foram criadas 3 variáveis de ambiente, onde cada uma, executa uma operação independente. Por padrão, todas são True. Variáveis: RUN_INSERTS_POSTGRES=True; RUN_INSERTS_MONGO=True; RUN_PUBLISHER=True;

* Criado streaming do postgres

- Segunda feira, 17/12/2018 15:43

* Reduzida pela metade a quantidade de dados estáticos gerados;
* Resolvido bug da geração "streaming" do postgres 
* QUANTIY_RECORDS recebe o valor 1250000