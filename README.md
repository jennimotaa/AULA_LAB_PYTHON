# 🔧 Lab Python 01: Limpeza e Manipulação de Dados com Pandas

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jennimotaa/AULA_LAB_PYTHON/blob/main/Lab_Python_01_Limpeza_e_Manipulacao_Dados.ipynb)

> **Sua Missão:** Você assumiu o papel de **Mecânico(a) de Dados** em uma empresa de varejo. O relatório mensal de vendas está falhando porque é alimentado por planilhas desorganizadas e inconsistentes. Seu desafio é diagnosticar, limpar, cruzar e resumir esses dados sozinho(a) usando **Python e Pandas no Google Colab**.

---

## 🧭 Como Fazer Esta Atividade com Autonomia

1. **Baixe e extraia os arquivos** (`sales_data.csv` e `product_inventory.xlsx`) da pasta `data/` do material da aula no seu computador.
2. **Abra o notebook no Google Colab** clicando no botão **Open in Colab** acima (ou pelo link enviado) e faça **Arquivo > Salvar uma cópia no Drive** para não perder seu progresso.
3. **Faça o upload manual dos arquivos no Colab:**
   - Clique no ícone de **Pasta (`📁`)** no menu lateral esquerdo.
   - Clique em **Fazer upload para o armazenamento da sessão** (ícone de folha com seta para cima).
   - Selecione `sales_data.csv` e `product_inventory.xlsx` da sua máquina.
   - *Dica:* Se quiser ter certeza do caminho do arquivo, passe o mouse sobre ele na barra lateral, clique nos **três pontinhos (`⋮`)** e escolha **Copiar caminho**.
4. **Execute célula por célula** com `Shift + Enter`, preenchendo os trechos marcados com `# TODO` antes de avançar para a próxima etapa.

---

## 🛠️ Guia Passo a Passo das 5 Tarefas (Com Pistas, Sem Spoiler!)

### 🔍 Tarefa 1: Importar e Inspecionar os Dados
*Antes de sair limpando qualquer coisa, faça o diagnóstico do paciente.*

- **O que fazer:** Carregue o CSV com `pd.read_csv(...)` e o Excel com `pd.read_excel(...)`, depois use `.info()` e `.head()` nos dois DataFrames.
- **Pista de detetive:**
  - Compare o total de linhas de `sales_data` com o `Non-Null Count` de cada coluna: há alguma coluna com valor faltando?
  - Olhe com atenção para o nome da coluna que identifica o produto em `sales_data` e em `inventory_data`. Eles são exatamente iguais ou têm diferença de escrita?

---

### 🧹 Tarefa 2: Limpar e Padronizar
*No dia a dia de dados, corrigir exige entender o contexto para não estragar a análise.*

- **Parte A — Valor ausente em `Price`:**
  - Em `sales_data`, existe um registro sem preço (`NaN`). Em vez de apagar a linha inteira (o que faria você perder a quantidade vendida daquele registro), preencha o valor ausente usando `.fillna(...)` combinado com a média da própria coluna (`.mean()`).
- **Parte B — Padronizar a chave de ligação:**
  - Para cruzar as duas tabelas sem dor de cabeça, deixe a coluna de ID do produto com o **mesmo nome** nos dois DataFrames usando `.rename(columns={'nome_antigo': 'nome_novo'})`.
- **Autochecagem:** Rode `.info()` novamente e confirme que não há mais valores nulos em `Price` e que os nomes das colunas de ID combinam.

---

### 🔗 Tarefa 3: Cruzar as Tabelas (`Merge`)
*A tabela de vendas tem o código do produto, mas o relatório precisa do nome do produto.*

- **O que fazer:** Use `pd.merge()` passando `sales_data`, `inventory_data`, a coluna chave em `on=...` e `how='left'` para manter todas as vendas.
- **Pista:** Se você padronizou a coluna de ID na Tarefa 2, o parâmetro `on` recebe uma única string com esse nome exato. Inspecione `merged_data.head()` para confirmar que `ProductName` apareceu!

---

### 📊 Tarefa 4: Agrupar e Agregar (`GroupBy`)
*Hora de transformar linhas de venda em resumo por produto.*

- **O que fazer:** Agrupe `merged_data` pelo nome do produto usando `.groupby(...)` e aplique `.agg({...})` para somar (`'sum'`) a quantidade e o preço.
- **Pista de sintaxe:** Dentro de `.agg({...})`, você monta um dicionário onde a **chave** é o nome da coluna numérica (entre aspas) e o **valor** é a função de agregação (`'sum'`).

---

### 📈 Tarefa 5: Criar a Tabela Dinâmica (`Pivot Table`)
*Resuma as quantidades vendidas cruzando produto e data.*

- **O que fazer:** Use `merged_data.pivot_table(...)` definindo:
  - `index`: coluna que vai virar as **linhas** (nome do produto);
  - `columns`: coluna que vai virar as **colunas** (data da venda);
  - `values`: coluna numérica que será resumida (quantidade);
  - `aggfunc`: `'sum'`.
- **Pista:** A linha `.fillna('')` já ajuda a deixar os espaços vazios limpos no final — observe como a tabela ganha o formato de matriz por data.

---

## 🚨 Socorro! Deu Erro — O Que Olhar Primeiro?

| Sintoma / Erro | Causa Mais Comum | Como Resolver Sozinho(a) |
| :--- | :--- | :--- |
| `FileNotFoundError` | Arquivo não foi enviado para a sessão atual do Colab ou o caminho está diferente | Reenvie o arquivo na aba `📁` e confira o nome/caminho exato entre aspas |
| `KeyError` na Tarefa 3, 4 ou 5 | Nome da coluna digitado errado (maiúscula/minúscula ou underline) ou célula anterior não foi rodada | Confira os nomes exatos com `.columns` e rode as células anteriores com `Shift + Enter` |
| Resultado diferente do esperado na Tarefa 3 | A coluna de ID não foi padronizada antes do `merge` | Revise a Tarefa 2, execute a célula de limpeza e rode o `merge` novamente |
| Colab perdeu os arquivos | A sessão reiniciou por inatividade | Faça o upload de `sales_data.csv` e `product_inventory.xlsx` novamente e rode as células em ordem |

---

## 🎯 Conferência de Resultado Esperado

Ao final das **Tarefas 4 e 5**, confira se a lógica dos seus resultados bate com este panorama:
- **Por produto (Tarefa 4):** 4 produtos aparecem no resumo (`Doohickey D`, `Gadget B`, `Thingamajig C` e `Widget A`), com as somas de quantidade e preço correspondentes às vendas.
- **Por produto e data (Tarefa 5):** Cada venda aparece na data exata do seu registro (`2024-11-01` a `2024-11-05`), com as quantidades distribuídas nas respectivas colunas de data.

---

## ✅ Checklist Final para Entrega e Autoavaliação

- [ ] Fiz o upload manual de `sales_data.csv` e `product_inventory.xlsx` no Google Colab.
- [ ] Executei todas as células de código em ordem (`Shift + Enter`) sem erros.
- [ ] Baixei meu notebook concluído em **Arquivo > Fazer download > Fazer download do .ipynb**.
- [ ] Respondi ao questionário de autoavaliação **DA-FM-TUC-AS5** no **Canvas**[cite: 7].
