# 1. Yard Allocation / Stack Status

## 1.1 Cadastrando Allocation Filters

Os **Allocation Filters** são usados para definir as características físicas de um contêiner e são utilizados na criação de **Allocation Groups**.

1. Abrir o XPS.
2. Acessar o menu **Yard → Allocation Filters**.
3. Clicar em **Actions → New Filter**.
4. No formulário **Allocation Filter Edit**, definir as características desejadas.
5. Clicar em **Salvar**.

> [!NOTE]
> Cada contêiner pode estar contido em **apenas um** *Allocation Filter*.

---

## 1.2 Cadastrando Allocation Groups

**Allocation Group** é o conjunto de atributos de rota de um contêiner.

1. Abrir o XPS.
2. Ir ao menu **Yard → Show Allocation**.
3. Escolher uma das formas abaixo para criar *Allocation Groups*.

### Opção 1 — A partir do painel *Yard Allocations*

- Selecione **categoria**, **tipo de transporte** e **porto**.
- Clique em **New Allocation Group** e selecione um **Allocation Filter**.
- O *Allocation Group* será criado conforme as características selecionadas.

### Opção 2 — A partir de contêineres selecionados

- Selecione **categoria** e **tipo de transporte**.
- Selecione um ou mais contêineres para gerar os *Allocation Groups*.
- Na tela **Yard Allocations**, clique em **Actions → Generate Groups**.
- O sistema criará os **Allocation Groups** para os contêineres selecionados.

---

## 1.3 Cadastrando Allocation Ranges

**Allocation Range** é a **área** onde serão descarregados os contêineres de um *Allocation Group*.

1. Abrir o XPS.
2. Ir ao menu **Yard → Show Allocation**.
3. Na tela **Yard Allocation**, filtrar por **navio** e/ou **categoria** para escolher o *Allocation Group*.
4. No pátio, **selecione a área** que será utilizada para receber as unidades do *Allocation Group*.
5. Com a área selecionada, **clique no grupo** que será recebido na área escolhida.
6. Para **configurar a forma de descarregamento**, dê **duplo clique** no *range* e ajuste:
   - **Tier Range** — altura (número de camadas) para descarregar as unidades.
   - **Fill Direction** — direção do preenchimento.
   - **Fill Sequence** — sequência do preenchimento.
   - **Leave Key Slots** — reservar espaços para remoções na pilha.
   - **Activation**:
     - Ativar ou desativar o *range*.
     - Proteger para que o *range* **não seja deletado** automaticamente quando acabar a capacidade.
     - Definir **quando** o *range* deve **começar** e/ou **parar** de ser utilizado.
7. **Manutenção do Allocation Range**:
   - Clique com o botão direito do mouse sobre o *range* para acessar opções como **Delete Range**.
   - Se o *range* for o **único** do *Allocation Group*, ao deletá-lo o sistema perguntará se você também deseja **deletar o Group**.

---

## 1.4 Quick Allocation

*Quick Allocation* é um método para criar rapidamente um **Allocation Group** e seu **Allocation Range**.

1. Abrir o XPS.
2. Selecione as **unidades** para as quais deseja criar um *Quick Allocation*.
3. Abra a **bay** do pátio onde as unidades serão descarregadas.
4. Selecione a **área dentro da bay**, **de baixo para cima**, onde as unidades serão descarregadas.
5. Uma janela aparecerá com as **informações dos contêineres** selecionados. Revise/ajuste e clique em **Make Group**.

> [!TIP]
> As unidades devem possuir **os mesmos atributos** para utilizar *Quick Allocation* de forma correta.

6. Na parte inferior da bay, as **rows** selecionadas ficarão **reservadas** para a descarga do *Allocation Group* criado.
7. **Manutenção do Allocation Range**: utilize o botão direito sobre o *range* para opções como **Delete Range**. Se o *range* for o único do *Allocation Group*, o sistema perguntará se deseja **deletar o Group**.

---

## 1.5 Templates de Allocation Groups

O XPS permite **salvar** e **reutilizar** *templates* de *Allocation Groups*.

### 1.5.1 Salvar template

1. Abrir o XPS.
2. Ir ao menu **Yard → Show Allocation**.
3. Filtrar os *groups* que deseja salvar como *template*.
4. Clique em **Actions → Save Template** e escolha onde salvar o arquivo.

### 1.5.2 Utilizar template salvo

1. Abrir o XPS.
2. Ir ao menu **Yard → Show Allocation**.
3. Clique em **Actions → Apply Template** e selecione o arquivo desejado.

---

## 1.6 Direct Allocation Groups (DAG)

**Direct Allocation Group (DAG)** serve para **reservar uma área nomeada** na qual o sistema **não irá alocar contêineres**.

1. Abrir o XPS.
2. Ir ao menu **Yard → Show Allocation**.
3. Na janela **Yard Allocations**, selecione **categoria**, **tipo de transporte** e **porto**.
4. Em **Actions**, clique em **Create DAG**.
5. Na janela exibida, **informe o nome** do DAG e confirme.

---

## 1.7 Stack Status

*Stack Status* permite definir **status** nas *bays* do pátio (ex.: limitar altura de *reefer* e *não reefer*).

1. Abrir o XPS.
2. Selecionar a **área** que deseja configurar.
3. Com a área selecionada, ir ao menu **Yard → Set Stack Status**.
4. Na janela exibida, escolha os **status** desejados:
   - **Men Working** — Indica que existem homens trabalhando na região selecionada.
   - **Reefer Status** — Indica se existem tomadas na região e até qual altura.
   - **Protect Status** — Prioriza a saída de unidades vazias ou bloqueia a seleção de vazios nessa área.
   - **Stacking Limits** — Define a **altura máxima** de empilhamento na *bay*.
   - **Prevent High Cubes** — Define se a *bay* pode receber (ou não) unidades **HC**.
   - **Stack Status** — Indica limitações físicas (hidrantes, postes, construções, etc.).
   - **Nota** — Campo livre para anotações sobre a *bay*.
   
   Após a configuração, a **área no pátio** fica **marcada conforme os status** definidos.
5. **Manutenção do Stack Status**:
   - Para remover um status, selecione a área, acesse **Set Stack Status** e escolha a **opção inversa** (ex.: de **Men Working** para **Men Not Working**).

---

> Documento convertido para **Markdown** a partir do manual original, com ajustes de formatação e padronização de termos para uso no GitHub.
