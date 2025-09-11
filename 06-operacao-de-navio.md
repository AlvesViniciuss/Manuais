# 6. Operação de Navio

# 6.1 Planejar descarga do navio
1. Abrir o XPS;
2. Acessar o menu Vessel→ Open para abrir o navio desejado;
3. Acessar o menu Container → Find Again → Descarga de Navio;
4. Clicar no botão “List” da janela “Container Find Filter Edit”;
5. Gerar um Recap da lista de que foi criada;
6. No Recap que foi criado escolher o formato “Preplan” (ver tópico Recap):
7. Abrir a tela de Yard Allocation (ver tópico Cadastrando as Allocation Groups);
8. Utilizar o recap para selecionar a categoria e o navio do grupo de contêineres que deseja criar alocação;
9. Utilizar o Yard Allocation para selecionar as mesmas características que foram selecionadas no Recap;
10. Acessar a opção Actions → Generate Groups da janela Yard Allocations;
Notar que o outbound tipo “Truck” são unidades de importação, sendo assim na janela Yard Allocations a Categoria deve ser “Import” e o Carrier Kind deverá ter alguma informação referente ao navio de descarga.
11. Repetir o processo acima de maneira que todos os contêineres da lista de descarga do navio tenham um “Allocation Group”;
12. Criar o Allocation Range (ver tópico Cadastrando as Allocation Ranges) para reservar a área onde os grupos serão descarregados;
13. Fazer a segregação de unidades que possuem grupos específicos (ex. Inspeção) e precisam ser descarregadas em lugar diferente das demais. Para isso utilizar o recap e selecionar as unidades do grupo, em seguida selecionar a ferramenta Bucket e clicar no heap ou no slot específico (ver tópico Criar - Ativar - Deletar Work Queue);
Notar que, se necessário, ainda podemos aplicar um “Lock” nas instruções, assim elas não poderão ser modificadas (ver tópico Lock / Unlock)
# 6.2 Descarga de Twin
1. Abrir o XPS;
2. Reservar / criar as Yard Allocation nas áreas que deseja descarregar os twins (ver tópicos Cadastrando as Allocation Filters, Cadastrando as Allocation Groups e Cadastrando as Allocation Ranges);
3. Criar os CHE Ranges para os equipamentos que irão trabalhar (ver tópico Criando Che Range);
4. Dividir as instruções ativando a opção alternate range. Para isso é preciso clicar sobre o range no allocation group ou clicar com o botão direito sobre o range na área e selecionar a opção open group, por fim escolher a opção alternate range;
# 6.3 Embarque de Twin
1. Abrir o XPS;
2. Acessar o menu Control > EC console, em seguida selecionar o P.O.W (PT) e modificar o MODE para manual para que o sistema não puxe carreta automaticamente;
3. Abrir o navio através do menu Vessel → Open;
4. Abrir o Crane Work List no menu Vessel → Crane Work list;
5. Abrir a Work Queue e selecionar os containers que irão aparecer na tela do operador (com o comando MARK FOR FETCH (PUT ON JOB LIST));
Obs. Os containers de embarque no Twin irão aparecer com uma “corda” ao lado do sequenciamento informando os pares.
# 6.4 Embarque de Twin Automático
1. Abrir o XPS;
2. Acessar o menu Control → EC console;
3. Selecionar o P.O.W (PT) e em seguida selecionar a opção Actions → Set 2x20’s for trucks → “2x20’s for Load Only”;
4. Altere o MODE para trucks para que o sistema puxe carreta automaticamente;
5. Abrir o navio Vessel > Open
6. Abrir o Crane Work List através do menu Vessel → Crane Work list;
7. Abrir /ativar a Work Queue
Obs. Os containers de embarque no Twin irão aparecer com uma “corda” ao lado do sequenciamento informando os pares.
# 6.5 Operação de navio com dual cycle
1. Abrir o XPS;
2. Acessar o menu Control → EC console;
3. Selecionar o P.O.W (PT) e em seguida selecionar a opção Actions → Set Cycle Mode → Dual;
4. Marcar como trucks na coluna MODE para que o sistema puxe carreta automaticamente;
5. Abrir o navio através do menu Vessel → Open;
6. Abrir o Crane Work List através do menu Vessel → Crane Work list;
7. Colocar as carretas no Pool do PT (ver tópico Adicionar os equipamentos ao Pool selecionado);
8. Ativar as Works Queues de descarga e de embarque (ver tópico Criar - Ativar - Deletar Work Queue);
9. Criar os CHE Ranges dos equipamentos (ver tópico Criando Che Range);
# 6.6 Utilizar mais de um equipamento por terno no embarque
1. Abrir o XPS;
2. Acessar o menu Planning → Maintain Queue;
3. Abrir a Work Queue que deseja dividir para mais de um equipamento;
Notar que temos o RTG02 para carregar a bay 1D193 e o RTG01 para carregar a bay 1D203, sendo que as primeiras instruções estão com o RTG02.
4. Ajustar a sequência de maneira que as instruções serão enviadas uma de cada bay e não todas de uma bay e depois de outra;
Ou
Assim o sistema irá enviar as carretas simultaneamente para os dois equipamentos de pátio;
# 6.7 Quebra de RTG/RS durante a descarga
O que fazer quando um equipamento quebrar em cima de uma bay de descarga?
1. Verificar se existe outros ranges para a allocation group que está onde o RTG ou RS quebrou;
Se não existir crie um novo Allocation Range.
2. Desativar o Allocation Range onde o equipamento estiver quebrado;
3. Criar um CHE Range do equipamento que irá trabalhar na nova área de descarga;
Exemplo: O RTG02 será o novo equipamento a trabalhar na descarga
4. Abrir a Work Queue de descarga onde estão as instruções;
5. Selecionar e utilizar a função Assign Position (CTRL + A) ou mudar manualmente se houver carretas carregas com instruções para a área antiga;
# 6.8 Quebra de RTG/RS durante o embarque
O que fazer quando um equipamento quebrar em cima de uma bay de embarque?
Exemplo: RTG01 estava planejado para mandar embarque na 1D193 e 1D203 e quebrou na 1D203.
1. Parar de enviar as carretas;
2. Verificar na work queue em que o equipamento estava trabalhando e se existem outras instruções para ser carregada por outro equipamento;
Verificado a possibilidade criar um CHE Range para o novo equipamento que irá trabalhar na outra bay e/ou apagar o CHE Range do equipamento que estiver quebrado.
3. Ajustar a Sequência das instruções ou usar o Bypass;
4. Remover as carretas que já estavam destinadas a buscar contêineres das instruções da bay antiga;
5. Liberar as carretas:
