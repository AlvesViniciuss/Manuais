# 1. Yard Allocation / Stack Status

# 1.1 Cadastrando as Allocation Filters
Os Allocation Filters são usados para definirmos as características físicas de um contêiner, eles são utilizados no Allocation Group.
1. Abrir o XPS;
2. Acessar o menu Yard → Allocation Filters;
3. Clicar em Action, opção New Filter;
O formulário Allocation Filter Edit será exibido para que possamos definir as características desejadas:
4. Definir as características desejadas;
5. Clicar em Salvar.
OBS: Cada contêiner pode estar contido em apenas um allocation filter.
# 1.2 Cadastrando as Allocation Groups
Allocation Group é o conjunto de atributos de rota de um contêiner.
1. Abrir o XPS;
2. Ir no menu "Yard";
3. Clicar na opção "Show Allocation";
4. Escolha uma das 02 formas de criar “Allocation Groups”:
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
1. Abrir o XPS;
2. Ir no menu "Yard";
3. Clicar na opção "Show Allocation";
4. Na tela “Yard Allocation”, filtrar por navio e ou categoria, para escolher qual Allocation Group será selecionado;
5. No pátio selecione a área que será utilizada para o receber as unidades do “Allocation Group”;
6. Com a área selecionada, clique em cima do grupo que você quer que seja recebido na área escolhida;
7. Para configurar a forma que os contêineres serão descarregados:
Dar um duplo clique em cima do range;
Tier Range - Configurar a altura que as unidades serão descarregadas;
Fill Direction - Escolher a direção que as unidades serão descarregadas;
Fill sequence - Escolher a sequência que as unidades serão descarregadas;
Leave Key Slots - Deixar espaço para remoção na pilha;
No frame Activation podemos:
 Ativar e desativar o range;
 Proteger que o range seja deletado quando acabar as vagas do mesmo;
 Definir quando o range deverá começar e/ou parar de ser utilizado;
8. Manutenção do allocation range:
Clicando com o botão direito do mouse em cima do range temos algumas opções e entre elas temos a opção de deletar o Range.
Quando clicamos em deletar range e o mesmo é o único da allocation group, o sistema apresenta uma mensagem perguntando se você gostaria de deletar o group.
# 1.4 Quick Allocation
Quick Allocation é um método de criar allocation grupo e allocation range de uma maneira rápida;
1. Abrir o XPS;
2. Selecione as unidades que deseja criar um quick allocation;
3. Abra a bay do pátio onde as unidades selecionadas serão descarregadas;
4. Selecione a área dentro da bay, de baixo para cima, onde as unidades serão descarregadas;
5. Depois de selecionar a área, aparecerá uma janela com as informações dos contêineres selecionados, essas informações podem ser alteradas nesse momento, se estiver tudo correto clique em “Make Group”.
Notar que as unidades devem ter os mesmos atributos.
6. Na parte inferior da bay, as rows selecionadas ficarão reservadas para a descarga desse allocation group que foi criado;
7. Manutenção do allocation range:
Clicando com o botão direito do mouse em cima do range temos algumas opções e entre elas temos a opção de deletar o Range.
Quando clicamos em deletar range e o mesmo é o único da allocation group, o sistema apresenta uma mensagem perguntando se você gostaria de deletar o group.
# 1.5 Templates de Allocation Groups
O XPS da possibilidade de salvar e utilizar templates de allocations groups.
## 1.5.1 Salvar Templates
1. Abrir o XPS;
2. Ir no menu "Yard";
3. Clicar na opção "Show Allocation";
4. Filtrar os groups que deseja salvar o template;
5. Clique em actions → Save Template e escolha onde irá salvar o arquivo;
## 1.5.2 Utilizar templates salvos
1. Abrir o XPS;
2. Ir no menu "Yard";
3. Clicar na opção "Show Allocation";
4. Clique em actions → Apply Template e escolhe o arquivo;
# 1.6 Direct Allocation Groups
Direct Allocation Group serve para que possamos reservar uma área (com um nome), aonde o sistema não irá jogar contêineres.
1. Abrir o XPS;
2. Ir no menu "Yard";
3. Clicar na opção "Show Allocation";
4. Na janela Yard Allocations, você poderá selecionar categoria, tipo de transporte e porto;
5. Em Actions clique em create DAG;
6. Na janela que irá aparecer escreva o nome do DAG;
# 1.7 Stack Status
Stack Status serve definirmos diversos status das bays do pátio, como por exemplo: Limitar altura de reefer e não reefer.
1. Abrir o XPS;
2. Selecionar a área que deseja configurar;
3. Com a área selecionada, vá ao menu YARD e escolha a opção Set Stack Status;
4. Aparecerá uma janela com algumas opções de status para ser escolhido;
Men Working – Indica que existem homens trabalhando na regição selecionada;
Reefer Status – Indica se existem tomadas nesse região e até qual altura existe essas tomadas;
Protect Status – Indica se a bay tem alguma prioridade para saida de unidades vazias ou bloqueio para que o sistema não escolha unidades vazias dessa área;
Stacking Limits – Indica a altura maxima que as unidades pode ser descarregadas dessa bay;
Prevent High Cubes – Indica se a bay pode receber ou não unidades HC;
Stack Status – indica se a bay possue alguma limitação como hidrantes, postes, contruções e etc.
Nota – O espaço vazio serve para colocar alguma anotação sobre a bay;
Depois de escolhido a area no pátio fica marcado de acordo
5. Manutenção do Stack Status:
Para remover algum Stack Status, basta selecionar a área que deseja remover e ir à tela Set Stack Status e escolher a opção para remover, como por exemplo, para Men Working, selecionar a opção Men Not Working para que a bay volte ao normal.
