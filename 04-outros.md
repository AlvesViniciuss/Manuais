# 4. Outros

# 4.1 Criação dos Find Container List
Find Container List são filtros de busca de contêineres;
A criação dos Find Container List é realizada no XPS
1. Abrir o XPS;
2. Acessar o menu Container → Find Container;
O formulário Container Find Filter Edit será exibido para que possamos definir as características desejadas:
3. Selecionar as características desejadas para a busca;
Podemos gerar um Recap ou list.
4. Salvar o filtro colocando um nome no campo “Filter Name” e clicando em “Save”;
5. Acessar o menu Container → Find Container list para visualizar, editar ou excluir os filtros salvos.
# 4.2 Criação dos Find Equipament List
Find Equipament List são filtros de busca de equipamentos;
1. Abrir o XPS;
2. Acessar o menu Control → Find Equipament;
O formulário Equipament Find Filter Edit será exibido para que possamos definir as características desejadas:
3. Preencher o campo “Filter Name” e em seguida clicar em “Save”;
4. Acessar o menu Control → Find Equipament List para visualizar os filtros salvos.
# 4.3 Instruções com carretas
Para utilizar carreta nas instruções será necessário possuir:
Work Queue (Consultar o tópico Criar - Ativar - Deletar Work Queue);
P.O.W (Consultar o tópico Criação de Pool e P.O.W);
Pool (Consultar o tópico Criação de Pool e P.O.W);
Carretas (Consultar no material Equipamentos - XPS);
1. Abrir o XPS;
2. Acessar o menu Planning → Maintan Queues;
3. Selecionar a work queue que deseja trabalhar e em seguida escolher a opção Actions → Assign to POW → POW desejado;
4. Acessar o menu Control → Pool & Equipment;
5. Selecionar as carretas que irão ser utilizadas através da tela “Pools & Equipment”, em seguida clicar na opção Actions → Assign Pool → Pool desejado;
6. Acessar o menu Control → EC Console;
7. Selecionar o POW que irá ser utilizado através da tela “EC Console”, em seguida clicar na opção Actions → Assign Pool → Pool desejado;
8. Acessar o menu Yard → Satellite View → Visualização desejada;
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
1. Abrir o XPS;
2. Selecionar a opção Weight Classes no menu Container:
3. Clicar em “New” na janela que abrir;
Na janela do print abaixo podemos definir se a faixa de peso é de algum serviço, tipo de contêiner ou porto. Nas lacunas onde temos o texto “Class” é onde colocamos o fim de cada classe, como no print abaixo:
Temos a opção de atualizar uma classe clicando em “Update Selected” ou criar uma nova clicando em “New Weight Class”
# 4.5 Criar instruções de trabalho
1. Abrir o XPS;
2. Abrir a(s) bay(s) onde deseja realizar as remoções;
3. Escolher uma das opções de seleção de contêineres na barra de ferramentas:
- Permite selecionar apenas um contêiner;
- Permite selecionar vários contêineres de uma vez:
Essa ferramenta também é usada para criação de instruções de trabalho para heaps,
4. Clicar no slot de destino da(s) unidade(s) selecionada(s);
Notar os contêineres que estão com um círculo verde são as instruções
As instruções de trabalho criadas irão para a work queue que estiver com o botão “Record” selecionada (ver tópico Gravar instruções na work queue (Record)), caso o botão não esteja selecionado o sistema irá criar uma work queue com a matrícula de quem criou as instruções:
# 4.6 Recebimento de Genset
1. Abrir o N4;
2. Acessar o menu Unit → Find One Unit;
3. Procurar a unidade e clicar de mais opções:
4. No menu “All Equipment” selecione o Genset da unidade e clique na opção (-) apenas depois que a unidade onde o Genset está acoplada seja esteja executada no pátio;
5. Depois de realizar a ação acima abra o XPS;
6. Buscar o Genset e notar que o mesmo ficou na mesma área que contêiner que o levou;
7. Selecionar o Genset e utilizar a ferramenta “Quick Stow” (CTRL + 3) e preencher o campo Position com a posição “GENSET” e clicar em stow e na próxima janela clique em continue:
# 4.7 Saída de Genset
1. Abra o XPS:
2. Abrir o Local Block “TIP”
3. Clique com o Botão direito do mouse em cima da unidade fictícia “GENSET” para visualizar qual a numeração do Genset que irá sair:
4. No N4 também é possível verificar qual é o genset que irá ser carregado e qual carreta irá levar o acessório (genset)
Na coluna Position temos a placa da carreta e no Unit Notes temos o número do genset.
5. Depois que o genset for carregado sobre a carreta o planner de pátio deverá abrir o N4;
6. Aplicar um clique duplo em cima da unidade e clicar em mais informações:
7. No menu All Equipment clicar em (+);
8. Preencha o campo Equipment Number com o número do genset e o Equipment Role como Accessory e clique em Save:
