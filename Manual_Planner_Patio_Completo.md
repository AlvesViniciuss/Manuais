# Manual Planner de Pátio — Completo

## Sumário
- [1. Yard Allocation / Stack Status](#1-yard-allocation--stack-status)
- [2. Cranes and RDTs / Pool & Equipment](#2-cranes-and-rdts--pool--equipment)
- [3. Maintain Queues](#3-maintain-queues)
- [4. Outros](#4-outros)
- [5. Ferramentas de Auxílio](#5-ferramentas-de-auxílio)
- [6. Operação de Navio](#6-operação-de-navio)
- [7. Operação de Pátio / Gate](#7-operação-de-pátio--gate)
- [8. Relatórios XPS](#8-relatórios-xps)

---

JOSÉ VITOR SANTANA DE MELO
STSA
APOSTILA PLANNER PÁTIO
Sumário

# 1. Yard Allocation / Stack Status .............................................................................................................................. 5


# 1.1 Cadastrando as Allocation Filters ................................................................................................................ 5


# 1.2 Cadastrando as Allocation Groups .............................................................................................................. 7


# 1.3 Cadastrando as Allocation Ranges ............................................................................................................ 11


# 1.4 Quick Allocation ........................................................................................................................................ 14


# 1.5 Templates de Allocation Groups ............................................................................................................... 17


## 1.5.1 Salvar Templates: .................................................................................................................................. 17


## 1.5.2 Utilizar templates salvos: ...................................................................................................................... 17


# 1.6 Direct Allocation Groups ........................................................................................................................... 18


# 1.7 Stack Status ............................................................................................................................................... 19


# 2. Cranes and RDTs / Pool & Equipment ............................................................................................................... 22


# 2.1 Equipamentos - XPS .................................................................................................................................. 22


# 2.2 Criação de Pool e P.O.W ........................................................................................................................... 26


# 2.3 Enviar uma mensagem para um equipamento ......................................................................................... 27


# 2.4 Associar ou desassociar um POW ao equipamento.................................................................................. 29


# 2.5 Carregar um contêiner a uma carreta ...................................................................................................... 30


# 2.6 Deslogar um equipamento ....................................................................................................................... 31


# 2.7 Suspender o equipamento do trabalho .................................................................................................... 32


# 2.8 Visualizar trabalhos ativos dos equipamentos ......................................................................................... 34


# 2.9 Adicionar os equipamentos ao Pool selecionado ..................................................................................... 35


# 2.10 Soltar instrução selecionada por um equipamento .................................................................................. 36


# 2.11 Criando Che Range .................................................................................................................................... 37


# 2.12 Apagar CHE Ranges ................................................................................................................................... 42


# 3. Maintain Queues ............................................................................................................................................... 43


# 3.1 Criar - Ativar - Deletar Work Queue .......................................................................................................... 43


## 3.1.1 Criar uma no Work Queue XPS ............................................................................................................. 44


## 3.1.2 Ativar work queue ................................................................................................................................ 46


## 3.1.3 Deletar work queue .............................................................................................................................. 47


# 3.2 Gravar instruções na work queue (Record) .............................................................................................. 48


# 3.3 Trocar as instruções entre work queues ................................................................................................... 49


# 3.4 Bloquear e desbloquear instruções .......................................................................................................... 52


# 3.5 Restaurar instrução ................................................................................................................................... 54


# 3.6 Habilitar e desabilitar instruções na tela do operador ............................................................................. 57


# 4. Outros ................................................................................................................................................................ 59


# 4.1 Criação dos Find Container List ................................................................................................................. 59


# 4.2 Criação dos Find Equipament List ............................................................................................................. 62


# 4.3 Instruções com carretas ............................................................................................................................ 64


## 4.3.1 Exemplo 01: Para escolher a carreta manualmente ............................................................................. 72


## 4.3.2 Exemplo 02: Para escolher as carretas automaticamente ................................................................... 73


# 4.4 Criar Faixa de Peso .................................................................................................................................... 74


# 4.5 Criar instruções de trabalho...................................................................................................................... 75


# 4.6 Recebimento de Genset ............................................................................................................................ 78


# 4.7 Saída de Genset ........................................................................................................................................ 81


# 5. Ferramentas de Auxílio ...................................................................................................................................... 84


# 5.1 Adiciona notas de aviso ou observação .................................................................................................... 84


# 5.2 Yard Impact View ...................................................................................................................................... 86


# 5.3 Check Yard Stowage .................................................................................................................................. 87


# 5.4 Yard Alarms ............................................................................................................................................... 90


# 5.5 List Heap .................................................................................................................................................... 92


# 5.6 Nonspecific Stowage ................................................................................................................................. 93


# 5.7 Display Yard Area ...................................................................................................................................... 94


# 5.8 Quick Stow ................................................................................................................................................ 96


# 5.9 Assign Position .......................................................................................................................................... 98


# 5.10 Show Move History ................................................................................................................................... 99


# 5.11 List Similar in Yard ................................................................................................................................... 100


# 5.12 Resequence ............................................................................................................................................. 101


# 5.13 Lock / Unlock ........................................................................................................................................... 103


# 5.14 Recap ....................................................................................................................................................... 104


# 6. Operação de Navio .......................................................................................................................................... 110


# 6.1 Planejar descarga do navio ..................................................................................................................... 110


# 6.2 Descarga de Twin .................................................................................................................................... 117


# 6.3 Embarque de Twin .................................................................................................................................. 118


# 6.4 Embarque de Twin Automático .............................................................................................................. 122


# 6.5 Operação de navio com dual cycle ......................................................................................................... 126


# 6.6 Utilizar mais de um equipamento por terno no embarque .................................................................... 130


# 6.7 Quebra de RTG/RS durante a descarga .................................................................................................. 132


# 6.8 Quebra de RTG/RS durante o embarque ................................................................................................ 133


# 7. Operação de Pátio / Gate ................................................................................................................................ 134


# 7.1 Consultar unidades agendadas no XPS ................................................................................................... 134


# 7.2 Como identificar e resolver os contêineres que o sistema não encontra área de destino (FLD) ........... 137


# 7.3 Scannear Container no Pátio .................................................................................................................. 138


# 7.4 Posicionamento de Container ................................................................................................................. 141


# 7.5 Repesagem .............................................................................................................................................. 142


# 8. Relatórios XPS .................................................................................................................................................. 144


# 8.1 EC Status Report (today) ......................................................................................................................... 144


# 8.2 EC Status Report (Yesterday) .................................................................................................................. 145


# 8.3 EC Production View ................................................................................................................................. 146


# 8.4 Analyze Allocation Filter ......................................................................................................................... 148


# 8.5 Analyze Allocation Group ........................................................................................................................ 150


# 8.6 Yard Utilization ........................................................................................................................................ 152


# 8.7 Bundle Contents Report .......................................................................................................................... 153


# 8.8 Allocation Summary ................................................................................................................................ 154

Roteiros por tarefa .................................................................................................................................................. 156
Planejar descarga de Navio ................................................................................................................................. 156

# 1. Yard Allocation / Stack Status


# 1.1 Cadastrando as Allocation Filters

Os Allocation Filters são usados para definirmos as características físicas de um contêiner, eles são utilizados no Allocation Group.

# 1. Abrir o XPS;


# 2. Acessar o menu Yard → Allocation Filters;


# 3. Clicar em Action, opção New Filter;

O formulário Allocation Filter Edit será exibido para que possamos definir as características desejadas:

# 4. Definir as características desejadas;


# 5. Clicar em Salvar.

OBS: Cada contêiner pode estar contido em apenas um allocation filter.

# 1.2 Cadastrando as Allocation Groups

Allocation Group é o conjunto de atributos de rota de um contêiner.

# 1. Abrir o XPS;


# 2. Ir no menu "Yard";


# 3. Clicar na opção "Show Allocation";


# 4. Escolha uma das 02 formas de criar “Allocation Groups”:

Opção 01:
Na janela Yard Allocations, você poderá selecionar categoria, tipo de transporte e porto;
Quando clicar em New Allocation Group o sistema irá solicitar que você selecione um Allocation Filter;
Quando selecionar um Allocation filter será criado o allocation group de acordo com as características selecionadas:
Opção 02:
Na janela Yard Allocations, você deverá selecionar categoria e tipo de transporte;
Selecionar um ou mais contêineres que deseja gerar os allocations groups:
Na tela “Yard allocations”, clique em “Actions” e depois “Generate Groups”:
Depois de clicar na opção “Generate Groups” com os contêineres selecionados, o sistema irá criar os “Allocations Groups”.

# 1.3 Cadastrando as Allocation Ranges

Allocation Range é o a área onde serão descarregados os contêineres de um Allocation Group.

# 1. Abrir o XPS;


# 2. Ir no menu "Yard";


# 3. Clicar na opção "Show Allocation";


# 4. Na tela “Yard Allocation”, filtrar por navio e ou categoria, para escolher qual Allocation Group será selecionado;


# 5. No pátio selecione a área que será utilizada para o receber as unidades do “Allocation Group”;


# 6. Com a área selecionada, clique em cima do grupo que você quer que seja recebido na área escolhida;


# 7. Para configurar a forma que os contêineres serão descarregados:

Dar um duplo clique em cima do range;
Tier Range - Configurar a altura que as unidades serão descarregadas;
Fill Direction - Escolher a direção que as unidades serão descarregadas;
Fill sequence - Escolher a sequência que as unidades serão descarregadas;
Leave Key Slots - Deixar espaço para remoção na pilha;
No frame Activation podemos:
-  Ativar e desativar o range;
-  Proteger que o range seja deletado quando acabar as vagas do mesmo;
-  Definir quando o range deverá começar e/ou parar de ser utilizado;

# 8. Manutenção do allocation range:

Clicando com o botão direito do mouse em cima do range temos algumas opções e entre elas temos a opção de deletar o Range.
Quando clicamos em deletar range e o mesmo é o único da allocation group, o sistema apresenta uma mensagem perguntando se você gostaria de deletar o group.

# 1.4 Quick Allocation

Quick Allocation é um método de criar allocation grupo e allocation range de uma maneira rápida;

# 1. Abrir o XPS;


# 2. Selecione as unidades que deseja criar um quick allocation;


# 3. Abra a bay do pátio onde as unidades selecionadas serão descarregadas;


# 4. Selecione a área dentro da bay, de baixo para cima, onde as unidades serão descarregadas;


# 5. Depois de selecionar a área, aparecerá uma janela com as informações dos contêineres selecionados, essas informações podem ser alteradas nesse momento, se estiver tudo correto clique em “Make Group”.

Notar que as unidades devem ter os mesmos atributos.

# 6. Na parte inferior da bay, as rows selecionadas ficarão reservadas para a descarga desse allocation group que foi criado;


# 7. Manutenção do allocation range:

Clicando com o botão direito do mouse em cima do range temos algumas opções e entre elas temos a opção de deletar o Range.
Quando clicamos em deletar range e o mesmo é o único da allocation group, o sistema apresenta uma mensagem perguntando se você gostaria de deletar o group.

# 1.5 Templates de Allocation Groups

O XPS da possibilidade de salvar e utilizar templates de allocations groups.

## 1.5.1 Salvar Templates:


# 1. Abrir o XPS;


# 2. Ir no menu "Yard";


# 3. Clicar na opção "Show Allocation";


# 4. Filtrar os groups que deseja salvar o template;


# 5. Clique em actions → Save Template e escolha onde irá salvar o arquivo;


## 1.5.2 Utilizar templates salvos:


# 1. Abrir o XPS;


# 2. Ir no menu "Yard";


# 3. Clicar na opção "Show Allocation";


# 4. Clique em actions → Apply Template e escolhe o arquivo;


# 1.6 Direct Allocation Groups

Direct Allocation Group serve para que possamos reservar uma área (com um nome), aonde o sistema não irá jogar contêineres.

# 1. Abrir o XPS;


# 2. Ir no menu "Yard";


# 3. Clicar na opção "Show Allocation";


# 4. Na janela Yard Allocations, você poderá selecionar categoria, tipo de transporte e porto;


# 5. Em Actions clique em create DAG;


# 6. Na janela que irá aparecer escreva o nome do DAG;


# 1.7 Stack Status

Stack Status serve definirmos diversos status das bays do pátio, como por exemplo: Limitar altura de reefer e não reefer.

# 1. Abrir o XPS;


# 2. Selecionar a área que deseja configurar;


# 3. Com a área selecionada, vá ao menu YARD e escolha a opção Set Stack Status;


# 4. Aparecerá uma janela com algumas opções de status para ser escolhido;

Men Working – Indica que existem homens trabalhando na regição selecionada;
Reefer Status – Indica se existem tomadas nesse região e até qual altura existe essas tomadas;
Protect Status – Indica se a bay tem alguma prioridade para saida de unidades vazias ou bloqueio para que o sistema não escolha unidades vazias dessa área;
Stacking Limits – Indica a altura maxima que as unidades pode ser descarregadas dessa bay;
Prevent High Cubes – Indica se a bay pode receber ou não unidades HC;
Stack Status – indica se a bay possue alguma limitação como hidrantes, postes, contruções e etc.
Nota – O espaço vazio serve para colocar alguma anotação sobre a bay;
Depois de escolhido a area no pátio fica marcado de acordo

# 5. Manutenção do Stack Status:

Para remover algum Stack Status, basta selecionar a área que deseja remover e ir à tela Set Stack Status e escolher a opção para remover, como por exemplo, para Men Working, selecionar a opção Men Not Working para que a bay volte ao normal.

# 2. Cranes and RDTs / Pool & Equipment


# 2.1 Equipamentos - XPS


# 1. Abrir o XPS;


# 2. Abrir o menu File e clicar em Maintain Cranes and RDTs;


# 3. Ativar o lápis de edição:


# 4. Habilitar a coluna Dec ID e verificar qual o próximo número da sequencia.


# 5. Clicar em Actions e na lista clique em New:


# 6. Preencher os dados:

Campos:
CHE ID = Próximo número da sequência que está na coluna Dec ID. Selecione a opção “As Decimal” para numerar o equipamento. CHE KIND = Selecione o tipo de equipamento. WEIGHT UNIT = selecione a unidade de medida. (MT refere-se a metric ton – toneladas) PROXIMITY RADIUS = Raio de Proximidade
Exemplo de tela preenchida:
Exemplo da lista de equipamento após o preenchimento:

# 7. Preencher dados do equipamento diretamente na lista de equipamentos:

Após isso clicar no lápis e equipamento cadastrado.

# 2.2 Criação de Pool e P.O.W

Pool são grupos de equipamentos que estão realizando as mesmas tarefas. Também é certo afirmar que é um ponto de trabalho que pode ser composto de uma ou conjunto de filas de trabalho;

# 1. Abrir o XPS;


# 2. Abrir o menu FILE → MAINTAIN Cranes and RDTs;


# 3. Ativar o lápis de edição;


# 4. Clicar na opção Actions → Pool;

Essa tela permite criação / edição de pool e P.O.W
Pool:

# 5. Selecionar a opção “New”;


# 6. Escrever o nome do pool na caixa de texto e clicar em Update Pool para criar o pool.

P.O.W:

# 7. Selecionar a opção “New”;


# 8. Escrever o nome do P.O.W na caixa de texto e clicar em Update P.O.W para criar o P.O.W.


# 2.3 Enviar uma mensagem para um equipamento


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o equipamento que deseja enviar a mensagem, ir ao menu Actions e selecionar uma das opções:

Send Message para enviar uma mensagem para o equipamento:
Send Emergency Stop para enviar uma mensagem de emergência para todos os equipamentos:

# 2.4 Associar ou desassociar um POW ao equipamento


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o equipamento que deseja associar a algum POW, ir ao menu Actions e selecionar uma das opções:

Assign to POW para associar o equipamento:
Clear from POW para remover o POW do equipamento:

# 2.5 Carregar um contêiner a uma carreta


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar a carreta e o contêiner que será carregado, vá ao menu Actions para selecionar a opção Place Container onto CHE e escolher se o contêiner irá ficar na frente, centro ou na ré da carreta.


# 2.6 Deslogar um equipamento


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o equipamento que deseja deslogar e ir ao menu Actions e selecionar a opção Reset Handler.


# 2.7 Suspender o equipamento do trabalho

Suspende o equipamento do trabalho (o equipamento continua logado), se o equipamento estiver selecionado uma instrução, quando ele terminar não terá um aproxima instrução.

# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o equipamento que deseja suspender e ir ao menu Actions e selecionar a opção Suspend Auto Disptch:

Os equipamentos que estão suspensos ficam com um círculo preto na frente do “desenho” do mesmo na coluna “Job Progress” como na RS12 do exemplo abaixo:

# 4. Para que o equipamento retorne a normalidade, selecionar o equipamento que deseja normalizar e vá ao menu Actions e selecionar a opção Resume Auto Dispatch:


# 2.8 Visualizar trabalhos ativos dos equipamentos

Visualizar as instruções ativas que os equipamentos estão realizando

# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Clicar no quadrado dentro da coluna Jobs List do equipamento que deseja visualizar as instruções;

Abrirá uma janela com as instruções ativas (Mark):

# 2.9 Adicionar os equipamentos ao Pool selecionado


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o Pool onde deseja adicionar um equipamento, no menu “Action”, selecionar a opção “Get Handler” (CTRL+8);


# 4. Digitar o handler ID (Nome) do equipamento na janela que irá abrir;


# 2.10 Soltar instrução selecionada por um equipamento


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o equipamento que deseja soltar a instrução que está selecionada por ele e em seguida, ir ao menu “Actions” para selecionar a opção “Abandon Job”.


# 2.11 Criando Che Range

Associar RTGs e RS a zonas de trabalho do pátio

# 1. Abrir o XPS;


# 2. Acessar o menu “Yard” → “Satellite View” e escolher qual região deseja utilizar;


# 3. Escolha a opção “CHE Range” no menu inferior do “Satellite View” que está aberto;


# 4. Selecionar as áreas onde os equipamentos de pátio (RTG e RS) irão trabalhar;


# 5. Clicar com o botão esquerdo do mouse em cima da área selecionada e escolher o equipamento que irá trabalhar nessa área;


# 6. Para criar “Che Range” em “Heap”, abrir o “Plan View” no menu “Yard” e depois selecionar o Heap que deseja utilizar:

No exemplo foi selecionado o “Heap” INSP

# 7. Com o heap selecionado, acessar ao menu “Control” e selecionar a opção “Pools & “Equipament”:


# 8. Selecionar o equipamento desejado e no menu “Actions” e em seguida, selecionar a opção “Assign to Heap Zone”;


# 2.12 Apagar CHE Ranges


# 1. Abrir o XPS;


# 2. Ir no menu Control e selecionar a opção Pool & Equipment;


# 3. Selecionar o equipamento que deseja remover o CHE Range e ir ao menu Actions e selecionar uma das opções:

Clear all Yard zone para apagar todos os CHE Ranges:
Clear one Yard zone para apagar CHE Ranges específicos:

# 3. Maintain Queues


# 3.1 Criar - Ativar - Deletar Work Queue

Work Queue é uma fila de trabalho, composta por diversas instruções de trabalho.

# 1. Abrir o XPS;


# 2. Acessar o menu Planning→ Maintain Queues


## 3.1.1 Criar uma no Work Queue XPS


# 1. Clicar no botão Actions


# 2. Clicar no botão New Queue


# 3. Digitar o nome da Work Queue na janela que abriu


# 4. Clicar em Create


## 3.1.2 Ativar work queue

Uma work queue só será visualizada pelo operador se for ativada no sistema.

# 1. Selecionar a Work Queue desejada;


# 2. Clicar na opção Action → Activate Work Queue.


## 3.1.3 Deletar work queue

Você pode excluir qualquer work queue vazia, exceto as work queues que estão no setting do XPS ou marcadas como permanentes. Para apagar um work queue vazia...

# 1. Selecionar a Work Queue desejada;


# 2. Clicar na opção Action→ Delete Queue.


# 3.2 Gravar instruções na work queue (Record)

A opção record serve para gravar as instruções que estão sendo criadas em uma Work Queue.

# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Abrir a Work Queue desejada;


# 4. Marcar a opção “Record”


# 3.3 Trocar as instruções entre work queues


# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Abrir as Work Queue desejadas;


# 4. Selecionar as unidades que irão para a nova work queue


# 5. Clicar no botão “ADD” da work queue de destino para que as instruções mantenham a sequência da work queue antiga;


# 6. Clicar no botão “Append” da work queue de destino para que as instruções não mantenham a sequência da work queue antiga;


# 3.4 Bloquear e desbloquear instruções


# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Abrir a Work Queue desejada;


# 4. Selecionar a instrução e no menu actions escolher a opção Bypass para bloquear a instrução ou Resume para liberar a instrução;


# 5. A instrução irá ficar laranja quando estiver bloqueada;


# 3.5 Restaurar instrução

Completar um movimento e/ou restaurar a posição inicial de um contêiner

# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Abrir a Work Queue desejada;


# 4. Selecionar a instrução que deseja restaurar a posição ou completar a instrução;


# 5. Selecionar a opção Reset Container;


# 6. Selecionar a opção desejada na janela “Reset Move”;


# 3.6 Habilitar e desabilitar instruções na tela do operador


# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Abrir a Work Queue desejada;


# 4. Selecionar a instrução e no menu Actions, marque a opção desejada:

Mark for fetch (put on job list) para colocar a instrução na tela do operador;
Mark for priority fetch first on job list para colocar a instrução em primeiro na tela do operador;
Clear Mark para retirar a instrução da tela;

# 4. Outros


# 4.1 Criação dos Find Container List

Find Container List são filtros de busca de contêineres;
A criação dos Find Container List é realizada no XPS

# 1. Abrir o XPS;


# 2. Acessar o menu Container → Find Container;

O formulário Container Find Filter Edit será exibido para que possamos definir as características desejadas:

# 3. Selecionar as características desejadas para a busca;

Podemos gerar um Recap ou list.

# 4. Salvar o filtro colocando um nome no campo “Filter Name” e clicando em “Save”;


# 5. Acessar o menu Container → Find Container list para visualizar, editar ou excluir os filtros salvos.


# 4.2 Criação dos Find Equipament List

Find Equipament List são filtros de busca de equipamentos;

# 1. Abrir o XPS;


# 2. Acessar o menu Control → Find Equipament;

O formulário Equipament Find Filter Edit será exibido para que possamos definir as características desejadas:

# 3. Preencher o campo “Filter Name” e em seguida clicar em “Save”;


# 4. Acessar o menu Control → Find Equipament List para visualizar os filtros salvos.


# 4.3 Instruções com carretas

Para utilizar carreta nas instruções será necessário possuir:
Work Queue (Consultar o tópico Criar - Ativar - Deletar Work Queue);
P.O.W (Consultar o tópico Criação de Pool e P.O.W);
Pool (Consultar o tópico Criação de Pool e P.O.W);
Carretas (Consultar no material Equipamentos - XPS);

# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Selecionar a work queue que deseja trabalhar e em seguida escolher a opção Actions → Assign to POW → POW desejado;


# 4. Acessar o menu Control → Pool & Equipment;


# 5. Selecionar as carretas que irão ser utilizadas através da tela “Pools & Equipment”, em seguida clicar na opção Actions → Assign Pool → Pool desejado;


# 6. Acessar o menu Control → EC Console;


# 7. Selecionar o POW que irá ser utilizado através da tela “EC Console”, em seguida clicar na opção Actions → Assign Pool → Pool desejado;


# 8. Acessar o menu Yard → Satellite View → Visualização desejada;

9. Escolher a opção “CHE Range” no menu inferior do “Satellite View” que está aberto;
10. Selecionar as áreas onde os equipamentos de pátio (RTG e RS) irão trabalhar;
11. Clicar com o botão esquerdo do mouse em cima da área selecionada e escolher o equipamento que irá trabalhar nessa área;
Caso precise deletar um “CHE range”, basta clicar em cima do range e escolher a opção “Delete Zone”;
12. Iniciar e acompanhar as instruções;
Ao abrir a Work Queue, na opção “Actions” existe a possibilidade de Ativar (Active Work Queue) e desativar (Deactive Work Queue) as work queue;
Na janela “EC Console”, coluna “Mode” é possível escolher se as carretas vão ser escolhidas manualmente ou automaticamente;
Trucks – Sistema escolhe as carretas automaticamente;
Manual – O Planner escolhe as carretas de cada instrução;
Stop – Para de mandar as carretas;

## 4.3.1 Exemplo 01: Para escolher a carreta manualmente

Marque a opção Manual da coluna Mode no EC console;
Ative a work queue e selecione a instrução que deseja enviar a carreta;
No Pool & Equipament selecione a carreta que deseja enviar e clique no campo Dispatch;
Depois disso o sistema irá enviar uma instrução para esta carreta ir buscar a unidade;
Para remover a carreta da instrução basta selecionar a carreta e ir no menu Actions, depois escolher a opção “Abandon Job”;

## 4.3.2 Exemplo 02: Para escolher as carretas automaticamente

Marque a opção Trucks da coluna Mode no EC console;
Ative a work queue;

# 4.4 Criar Faixa de Peso


# 1. Abrir o XPS;


# 2. Selecionar a opção Weight Classes no menu Container:


# 3. Clicar em “New” na janela que abrir;

Na janela do print abaixo podemos definir se a faixa de peso é de algum serviço, tipo de contêiner ou porto. Nas lacunas onde temos o texto “Class” é onde colocamos o fim de cada classe, como no print abaixo:
Temos a opção de atualizar uma classe clicando em “Update Selected” ou criar uma nova clicando em “New Weight Class”

# 4.5 Criar instruções de trabalho


# 1. Abrir o XPS;


# 2. Abrir a(s) bay(s) onde deseja realizar as remoções;


# 3. Escolher uma das opções de seleção de contêineres na barra de ferramentas:

- Permite selecionar apenas um contêiner;
- Permite selecionar vários contêineres de uma vez:
Essa ferramenta também é usada para criação de instruções de trabalho para heaps,

# 4. Clicar no slot de destino da(s) unidade(s) selecionada(s);

Notar os contêineres que estão com um círculo verde são as instruções
As instruções de trabalho criadas irão para a work queue que estiver com o botão “Record” selecionada (ver tópico Gravar instruções na work queue (Record)), caso o botão não esteja selecionado o sistema irá criar uma work queue com a matrícula de quem criou as instruções:

# 4.6 Recebimento de Genset


# 1. Abrir o N4;


# 2. Acessar o menu Unit → Find One Unit;


# 3. Procurar a unidade e clicar de mais opções:


# 4. No menu “All Equipment” selecione o Genset da unidade e clique na opção (-) apenas depois que a unidade onde o Genset está acoplada seja esteja executada no pátio;


# 5. Depois de realizar a ação acima abra o XPS;


# 6. Buscar o Genset e notar que o mesmo ficou na mesma área que contêiner que o levou;


# 7. Selecionar o Genset e utilizar a ferramenta “Quick Stow” (CTRL + 3) e preencher o campo Position com a posição “GENSET” e clicar em stow e na próxima janela clique em continue:


# 4.7 Saída de Genset


# 1. Abra o XPS:


# 2. Abrir o Local Block “TIP”


# 3. Clique com o Botão direito do mouse em cima da unidade fictícia “GENSET” para visualizar qual a numeração do Genset que irá sair:


# 4. No N4 também é possível verificar qual é o genset que irá ser carregado e qual carreta irá levar o acessório (genset)

Na coluna Position temos a placa da carreta e no Unit Notes temos o número do genset.

# 5. Depois que o genset for carregado sobre a carreta o planner de pátio deverá abrir o N4;


# 6. Aplicar um clique duplo em cima da unidade e clicar em mais informações:


# 7. No menu All Equipment clicar em (+);


# 8. Preencha o campo Equipment Number com o número do genset e o Equipment Role como Accessory e clique em Save:


# 5. Ferramentas de Auxílio


# 5.1 Adiciona notas de aviso ou observação


# 1. Abrir o XPS;


# 2. Acessar o menu Yard → Stack Notes;

Na janela “Stack Notes” é possível visualizar, adicionar e apagar notas;

# 5.2 Yard Impact View

Visualiza as demandas de cada bloco e máquina de uma forma gráfica

# 1. Abrir o XPS;


# 2. No menu “Yard” escolha a opção “Yard Impact View”


# 5.3 Check Yard Stowage

Mostra alguns problemas de empilhamento no pátio, como por exemplo, contêiner "voando", contêiner em área que possui "allocation group" diferente etc.

# 1. Abrir o XPS;


# 2. Acessar o menu Yard → Check Yard Stowage;

Na janela “Check Yard Stowage” é mostrado os contêineres com problemas de segregação.

# 3. Clicar na opção “Actions” → “Filter by Error No” para filtrar pelo número do erro;

Com clique duplo sobre a linha do erro, podemos ver o contêiner na bay.

# 5.4 Yard Alarms

Criar alarmes / avisos para problemas no pátio

# 1. Abrir o XPS;


# 2. No menu “Yard” escolha a opção “Yard Alarms...”;

Na janela “Yard Alarms” é possível configurar diversos tipos de alarmes e mensagens para avisar os usuários alguns problemas.

# 5.5 List Heap

Gerar Lista de contêineres que estão em Heaps

# 1. Abrir o XPS;


# 2. Acessar o menu Yard → List Heaps;

Na janela “Heap Area List” é possível verificar todas as unidades que estão em Heaps.

# 5.6 Nonspecific Stowage

Mostra as unidades que estão em alguma posição inválida.

# 1. Abrir o XPS;


# 2. Acessar o menu Yard → Nonspecific Stowage;

Na janela “Nonspecific Stowage” é possível verificar todas as unidades que estão com posição invalidada.

# 5.7 Display Yard Area

Abrir uma bay específica no pátio de forma rápida.

# 1. Abrir o XPS;


# 2. Acessar o menu Yard → Display Yard Area (atalho CTRL + Y);


# 3. Digitar a bay que deseja abrir e em seguida clicar em “OK”.


# 5.8 Quick Stow

Mudar a área de um contêiner.

# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Quick Stow (atalho CTRL + 3);


# 3. Digitar o contêiner e a posição que será colocado e em seguida a clicar em “Stow” para atualizar a posição do contêiner;

Depois que o contêiner é digitado aparecerá uma mensagem informando a área atual do contêiner.

# 5.9 Assign Position

Atribuir contêineres a posições específicas do pátio automaticamente, usando alocações de pátio.

# 1. Abrir o XPS;


# 2. Selecionar o(s) contêiner(es);


# 3. Acessar o menu Planning → Assign Position (atalho CTRL + A);

O Sistema irá planejar as unidades para onde estiver “yard allocation”.

# 5.10 Show Move History

Mostra o histórico de movimentos da unidade.

# 1. Abrir o XPS;


# 2. Selecionar o contêiner por lista ou bay view;


# 3. Acessar o menu Container → Show Move History;

Na janela “Moves for ....” é mostrado os movimentos já executados e ainda não executados do contêiner selecionado.

# 5.11 List Similar in Yard

Lista todas as unidades no pátio com as mesmas características.

# 1. Abrir o XPS;


# 2. Selecionar o(s) contêiner(es):


# 3. Acessar o menu Yard → List Similar in Yard (atalho CTRL + 6);

O Sistema irá mostrar uma lista de unidades similares.

# 5.12 Resequence

Criar uma nova sequência de instruções dentro do work queue

# 1. Abrir o XPS;


# 2. Abrir Work Queue que deseja sequenciar;


# 3. Selecionar as unidades na ordem que deseja sequenciar e em seguida acessar o menu Planning → Resequence (atalho CTRL + 1);

Na janela que abrirá você poderá restaurar a sequência inicial ou escolher um novo início para nova sequência.
Notar que para sequenciar a work queue de navio é preciso primeiro abrir o navio no sistema.

# 5.13 Lock / Unlock

Impede que as instruções sejam alteradas e/ou apagadas.

# 1. Abrir o XPS;


# 2. Selecionar o(s) contêiner(es);


# 3. Acessar o menu Planning → Lock para bloquear o(s) contêiner(es) e o menu Planning → Unlock para desbloquear;

As instruções ficam com uma marcação em vermelha quando estão com “Lock”.

# 5.14 Recap


# 1. Abrir o XPS


# 2. Abrir o menu Container > Find Container ou o atalho CTRL + 4


# 3. Definir os filtros para listar os containers


# 4. Nomear o filtro


# 5. Clicar em RECAP para filtrar os containers na tabela.


# 6. Definir as colunas do Recap. Escolher quais as informações adicionais serão mostradas no RECAP. Clique sobre o filtro e uma lista será aberta, escolha o filtro desejado.


# 7. Definir o tamanho das células. Para aumentar ou diminuir clique sobre a área cinza, depois de clicar um menu será aberto, escolha a opção Cell Cizes para definir o tamanho da informação dentro das células.


# 8. Definir o tamanho da tabela. Para aumentar ou diminuir clique sobre a área cinza, depois de clicar um menu será aberto, escolha a opção Headings para definir o tamanho da tabela.

9. Visualizar em porcentagem. Por padrão o sistema utiliza a informação de contagem, para modificar é preciso clicar no espaço cinza e escolher a opção PERCENT, após escolher o título da coluna TTL muda para o símbolo % e as informações são alteradas.
10. Informações adicionais. É possível adicionar mais informações dentro das células, clique no espaço cinza e escolha a opção CELLS INCLUDE, poderá adicionar informações com TEUS e PESO.
11. Salvar o RECAP. Clique no espaço cinza escolha a opção SAVE REPORT FORMAT, depois de clicar abrirá uma janela solicitando as informações de Nome do RECAP e qual usuário poderá utilizar.
12. Utilizar RECAP pronto. Clique no espaço cinza escolha a opção USE REPORT FORMAT, depois de clicar abrirá uma lista de recaps, escolha um.

# 6. Operação de Navio


# 6.1 Planejar descarga do navio


# 1. Abrir o XPS;


# 2. Acessar o menu Vessel→ Open para abrir o navio desejado;


# 3. Acessar o menu Container → Find Again → Descarga de Navio;


# 4. Clicar no botão “List” da janela “Container Find Filter Edit”;


# 5. Gerar um Recap da lista de que foi criada;


# 6. No Recap que foi criado escolher o formato “Preplan” (ver tópico Recap):


# 7. Abrir a tela de Yard Allocation (ver tópico Cadastrando as Allocation Groups);


# 8. Utilizar o recap para selecionar a categoria e o navio do grupo de contêineres que deseja criar alocação;

9. Utilizar o Yard Allocation para selecionar as mesmas características que foram selecionadas no Recap;
10. Acessar a opção Actions → Generate Groups da janela Yard Allocations;
Notar que o outbound tipo “Truck” são unidades de importação, sendo assim na janela Yard Allocations a Categoria deve ser “Import” e o Carrier Kind deverá ter alguma informação referente ao navio de descarga.
11. Repetir o processo acima de maneira que todos os contêineres da lista de descarga do navio tenham um “Allocation Group”;
12. Criar o Allocation Range (ver tópico Cadastrando as Allocation Ranges) para reservar a área onde os grupos serão descarregados;
13. Fazer a segregação de unidades que possuem grupos específicos (ex. Inspeção) e precisam ser descarregadas em lugar diferente das demais. Para isso utilizar o recap e selecionar as unidades do grupo, em seguida selecionar a ferramenta Bucket e clicar no heap ou no slot específico (ver tópico Criar - Ativar - Deletar Work Queue);
Notar que, se necessário, ainda podemos aplicar um “Lock” nas instruções, assim elas não poderão ser modificadas (ver tópico Lock / Unlock)

# 6.2 Descarga de Twin


# 1. Abrir o XPS;


# 2. Reservar / criar as Yard Allocation nas áreas que deseja descarregar os twins (ver tópicos Cadastrando as Allocation Filters, Cadastrando as Allocation Groups e Cadastrando as Allocation Ranges);


# 3. Criar os CHE Ranges para os equipamentos que irão trabalhar (ver tópico Criando Che Range);


# 4. Dividir as instruções ativando a opção alternate range. Para isso é preciso clicar sobre o range no allocation group ou clicar com o botão direito sobre o range na área e selecionar a opção open group, por fim escolher a opção alternate range;


# 6.3 Embarque de Twin


# 1. Abrir o XPS;


# 2. Acessar o menu Control > EC console, em seguida selecionar o P.O.W (PT) e modificar o MODE para manual para que o sistema não puxe carreta automaticamente;


# 3. Abrir o navio através do menu Vessel → Open;


# 4. Abrir o Crane Work List no menu Vessel → Crane Work list;


# 5. Abrir a Work Queue e selecionar os containers que irão aparecer na tela do operador (com o comando MARK FOR FETCH (PUT ON JOB LIST));

Obs. Os containers de embarque no Twin irão aparecer com uma “corda” ao lado do sequenciamento informando os pares.

# 6.4 Embarque de Twin Automático


# 1. Abrir o XPS;


# 2. Acessar o menu Control → EC console;


# 3. Selecionar o P.O.W (PT) e em seguida selecionar a opção Actions → Set 2x20’s for trucks → “2x20’s for Load Only”;


# 4. Altere o MODE para trucks para que o sistema puxe carreta automaticamente;


# 5. Abrir o navio Vessel > Open


# 6. Abrir o Crane Work List através do menu Vessel → Crane Work list;


# 7. Abrir /ativar a Work Queue

Obs. Os containers de embarque no Twin irão aparecer com uma “corda” ao lado do sequenciamento informando os pares.

# 6.5 Operação de navio com dual cycle


# 1. Abrir o XPS;


# 2. Acessar o menu Control → EC console;


# 3. Selecionar o P.O.W (PT) e em seguida selecionar a opção Actions → Set Cycle Mode → Dual;


# 4. Marcar como trucks na coluna MODE para que o sistema puxe carreta automaticamente;


# 5. Abrir o navio através do menu Vessel → Open;


# 6. Abrir o Crane Work List através do menu Vessel → Crane Work list;


# 7. Colocar as carretas no Pool do PT (ver tópico Adicionar os equipamentos ao Pool selecionado);


# 8. Ativar as Works Queues de descarga e de embarque (ver tópico Criar - Ativar - Deletar Work Queue);

9. Criar os CHE Ranges dos equipamentos (ver tópico Criando Che Range);

# 6.6 Utilizar mais de um equipamento por terno no embarque


# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintain Queue;


# 3. Abrir a Work Queue que deseja dividir para mais de um equipamento;

Notar que temos o RTG02 para carregar a bay 1D193 e o RTG01 para carregar a bay 1D203, sendo que as primeiras instruções estão com o RTG02.

# 4. Ajustar a sequência de maneira que as instruções serão enviadas uma de cada bay e não todas de uma bay e depois de outra;

Ou
Assim o sistema irá enviar as carretas simultaneamente para os dois equipamentos de pátio;

# 6.7 Quebra de RTG/RS durante a descarga

O que fazer quando um equipamento quebrar em cima de uma bay de descarga?

# 1. Verificar se existe outros ranges para a allocation group que está onde o RTG ou RS quebrou;

Se não existir crie um novo Allocation Range.

# 2. Desativar o Allocation Range onde o equipamento estiver quebrado;


# 3. Criar um CHE Range do equipamento que irá trabalhar na nova área de descarga;

Exemplo: O RTG02 será o novo equipamento a trabalhar na descarga

# 4. Abrir a Work Queue de descarga onde estão as instruções;


# 5. Selecionar e utilizar a função Assign Position (CTRL + A) ou mudar manualmente se houver carretas carregas com instruções para a área antiga;


# 6.8 Quebra de RTG/RS durante o embarque

O que fazer quando um equipamento quebrar em cima de uma bay de embarque?
Exemplo: RTG01 estava planejado para mandar embarque na 1D193 e 1D203 e quebrou na 1D203.

# 1. Parar de enviar as carretas;


# 2. Verificar na work queue em que o equipamento estava trabalhando e se existem outras instruções para ser carregada por outro equipamento;

Verificado a possibilidade criar um CHE Range para o novo equipamento que irá trabalhar na outra bay e/ou apagar o CHE Range do equipamento que estiver quebrado.

# 3. Ajustar a Sequência das instruções ou usar o Bypass;


# 4. Remover as carretas que já estavam destinadas a buscar contêineres das instruções da bay antiga;


# 5. Liberar as carretas:


# 7. Operação de Pátio / Gate


# 7.1 Consultar unidades agendadas no XPS


# 1. Abrir o XPS;


# 2. Acessar o menu Container → Find Again e escolher um dos filtros de agendamento;

As informações da janela que irá aparecer podem ser editadas, porém é recomendado que não editasse as informações de Category e Appointment Hour. Se alguma informação for editada não salve o filtro apenas gere listas e recaps.

# 3. Exibir a coluna Appt Hour para visualizar a hora da janela;


# 4. Exibir a coluna Time Till Appntmnt para visualizar quanto tempo falta para o início da janela. Quando a coluna Time Till Appntmnt estiver vazia é porque o agendamento já venceu ou esta durante a janela.


# 7.2 Como identificar e resolver os contêineres que o sistema não encontra área de destino (FLD)


# 1. Abrir o logical block “FLD” (com duplo clique) que está localizado na barra de ferramentas do XPS;

Na listagem FLD é possível verificar as unidades que o sistema não conseguiu encontrar uma área de destino.

# 2. Localizar uma posição para os contêineres listados usando a função “List Similar in Yard” (atalho CTRL + 6). Essa é a maneira mais simples de encontrar a melhor posição;


# 3. Abrir a bay desejada (da lista ou não), selecionar a instrução que está com FLD e clicar no slot para onde deseja que a instrução que está como FLD seja direcionada;

Notar que a janela FLD irá ficar vazia assim que for escolhido o slot para onde a unidade irá;

# 7.3 Scannear Container no Pátio


# 1. Abrir o XPS;


# 2. Abrir a Work Queue de Scanner através do menu Planning → Maintain Queues → Scanner;


# 3. Planejar a área de descarga dos containers que estão programados para passar nos Scanner;


# 4. Abrir o menu Control → Pools & Equipment e associar as RS/RTG e carretas ao Pool SCANNER;


# 5. Abrir o EC Console e colocar o MODE do P.O.W SCANNER em TRUCKS para aparecer às instruções na carreta automaticamente.


# 6. Ativar a Work Queue e fazer o acompanhamento da operação;


# 7.4 Posicionamento de Container


# 1. Abrir o XPS;


# 2. Acessar o menu Planning → Maintan Queues;


# 3. Abrir a Work Queue desejada;

Com a Work Queue do serviço que será realizado aberta é importante verificar as colunas Group, Scanner e Modalidade.
Assim conseguimos pegar um possível contêiner de inspeção que ainda não passou no scanner.

# 4. Crie os Che Ranges dos equipamentos que irão trabalhar nesta demanda (ver tópico Criando Che Range);


# 5. Habilitar as instruções na tela dos operadores (ver tópico Habilitar e desabilitar instruções na tela do operador);


# 7.5 Repesagem


# 1. Abrir o N4;


# 2. Acessar o menu Operations → Unit → Units;


# 3. Selecionar a unidade e clicar com o botão direito do mouse sobre ela para escolher a opção Transactions → Record Service Event;


# 4. Escolher um dos eventos de acordo com o local onde será feito a repesagem (RTG ou Gate);


# 5. Abrir o XPS;


# 6. Acessar o menu Planning → Maintain Queues;


# 8. Relatórios XPS


# 8.1 EC Status Report (today)

Gerar um relatório com as movimentações de contêiner de um período do dia

# 1. Abrir o XPS;


# 2. Acessar o menu Control → EC Status Report (today);


# 3. Inserir o intervalo de tempo no formato HH:MM-HH:MM;


# 8.2 EC Status Report (Yesterday)

Gerar um relatório com as movimentações de contêiner do dia anterior

# 1. Abrir o XPS;


# 2. Acessar o menu Control → EC Status Report (today);


# 8.3 EC Production View

Gera a produtividade de todos os P.O.W

# 1. Abrir o XPS;


# 2. Acessar o menu Control → EC Production View;


# 8.4 Analyze Allocation Filter

Mostra como estão os allocation filter dos contêineres no pátio.

# 1. Abrir o XPS;


# 2. Acessar o menu File → Diagnostics → Analyze Allocation Filter;


# 3. Exibir o resultado da análise através do menu Windows → Text "Notices";

O planner irá analisar se existe mais de 1 filtro para 1 tipo de contêiner ou se existe tipo de contêiner sem filtro.

# 8.5 Analyze Allocation Group

Analisa os allocation groups do pátio.

# 1. Abrir o XPS;


# 2. Acessar o menu File → Diagnostics → Analyze Allocation Group;


# 3. Exibir o resultado da análise através do menu Windows → Text "Notices".

O planner de pátio irá analisar se existem contêineres sem allocation group para atuar e zerar a quantidade de contêineres nessa condição.

# 8.6 Yard Utilization

Mostra como está a ocupação do pátio.

# 1. Abrir o XPS;


# 2. Acessar o menu Yard → Yard Utilization Report;

O planner de pátio utilizará o relatório para visualizar como está a utilização blocos por alturas e dos Heap por quantidade, incluindo como está a fila de gate out.

# 8.7 Bundle Contents Report

Relatório para listar todos os contêineres que fazem parte de um bundle.

# 1. Abrir o XPS;


# 2. Selecione as unidades bundles desejadas (por lista ou por bays);


# 3. Acessar o menu Container → Bundle Contents Report;


# 8.8 Allocation Summary

Verificar status das alocações de pátio.

# 1. Abrir o XPS;


# 2. Abrir a lista das unidades que deseja visualizar os detalhes de alocação;


# 3. Acessar o menu Yard → Allocation Summary;

Abrirá um formulário com as seguintes informações.
Group – Grupo de contêineres;
Range – Espaço físico reservado para os contêineres do grupo;
Count – Quantidade de teus do grupo de contêiner;
Plan – Quantidade de teus que precisam ser planejados;
Space – Quantidade de teus que o range suporta;
Margin – Quantidade de teus que irá sobrar ou faltar na área reservada;
Roteiros por tarefa
Planejar descarga de Navio

# 1. Planejar descarga do navio

Operação de Twin

# 1. Descarga de Twin


# 2. Embarque de Twin


# 3. Embarque de Twin Automático

Operação Dual Cycle

# 1. Operação de navio com dual cycle

Acompanhamento da Operação de Descarga

# 1. Recap


# 2. Ativar work queue


# 3. Lock / Unlock


# 4. Quebra de RTG/RS durante a descarga


# 5. Allocation Summary

Acompanhamento da Operação de Embarque

# 1. Recap


# 2. Ativar work queue


# 3. Bloquear e desbloquear instruções


# 4. Resequence


# 5. Lock / Unlock


# 6. Quebra de RTG/RS durante o embarque


# 7. Utilizar mais de um equipamento por terno no embarque

Transferência entre áreas
Posicionamentos

# 1. Posicionamento de Container


# 2. Instruções com carretas

Pesagem / Repesagem

# 1. Repesagem


# 2. Criando Che Range

Scanner

# 1. Scannear Container no Pátio

Operação de Gate

# 1. Consultar unidades agendadas no XPS


# 2. Cadastrando as Allocation Groups


# 3. Cadastrando as Allocation Ranges


# 4. Quick Allocation


# 5. Como identificar e resolver os contêineres que o sistema não encontra área de destino (FLD)


# 6. Criar instruções de trabalho


# 7. Recebimento de Genset


# 8. Saída de Genset
