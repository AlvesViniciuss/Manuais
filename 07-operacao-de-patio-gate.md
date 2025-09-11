# 7. Operação de Pátio / Gate

# 7.1 Consultar unidades agendadas no XPS
1. Abrir o XPS;
2. Acessar o menu Container → Find Again e escolher um dos filtros de agendamento;
As informações da janela que irá aparecer podem ser editadas, porém é recomendado que não editasse as informações de Category e Appointment Hour. Se alguma informação for editada não salve o filtro apenas gere listas e recaps.
3. Exibir a coluna Appt Hour para visualizar a hora da janela;
4. Exibir a coluna Time Till Appntmnt para visualizar quanto tempo falta para o início da janela. Quando a coluna Time Till Appntmnt estiver vazia é porque o agendamento já venceu ou esta durante a janela.
# 7.2 Como identificar e resolver os contêineres que o sistema não encontra área de destino (FLD)
1. Abrir o logical block “FLD” (com duplo clique) que está localizado na barra de ferramentas do XPS;
Na listagem FLD é possível verificar as unidades que o sistema não conseguiu encontrar uma área de destino.
2. Localizar uma posição para os contêineres listados usando a função “List Similar in Yard” (atalho CTRL + 6). Essa é a maneira mais simples de encontrar a melhor posição;
3. Abrir a bay desejada (da lista ou não), selecionar a instrução que está com FLD e clicar no slot para onde deseja que a instrução que está como FLD seja direcionada;
Notar que a janela FLD irá ficar vazia assim que for escolhido o slot para onde a unidade irá;
# 7.3 Scannear Container no Pátio
1. Abrir o XPS;
2. Abrir a Work Queue de Scanner através do menu Planning → Maintain Queues → Scanner;
3. Planejar a área de descarga dos containers que estão programados para passar nos Scanner;
4. Abrir o menu Control → Pools & Equipment e associar as RS/RTG e carretas ao Pool SCANNER;
5. Abrir o EC Console e colocar o MODE do P.O.W SCANNER em TRUCKS para aparecer às instruções na carreta automaticamente.
6. Ativar a Work Queue e fazer o acompanhamento da operação;
# 7.4 Posicionamento de Container
1. Abrir o XPS;
2. Acessar o menu Planning → Maintan Queues;
3. Abrir a Work Queue desejada;
Com a Work Queue do serviço que será realizado aberta é importante verificar as colunas Group, Scanner e Modalidade.
Assim conseguimos pegar um possível contêiner de inspeção que ainda não passou no scanner.
4. Crie os Che Ranges dos equipamentos que irão trabalhar nesta demanda (ver tópico Criando Che Range);
5. Habilitar as instruções na tela dos operadores (ver tópico Habilitar e desabilitar instruções na tela do operador);
# 7.5 Repesagem
1. Abrir o N4;
2. Acessar o menu Operations → Unit → Units;
3. Selecionar a unidade e clicar com o botão direito do mouse sobre ela para escolher a opção Transactions → Record Service Event;
4. Escolher um dos eventos de acordo com o local onde será feito a repesagem (RTG ou Gate);
5. Abrir o XPS;
6. Acessar o menu Planning → Maintain Queues;
