# 🔧 Lab Python 01: Limpeza e Manipulação de Dados com Pandas

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SEU-USUARIO/SEU-REPOSITORIO/blob/main/Data_Cleaning_and_Manipulation_Activity.ipynb)

> **Missão do Dia:** Você acaba de assumir como **Mecânico(a) de Dados** em uma empresa de varejo! O relatório mensal de vendas quebrou porque está sendo alimentado por planilhas desorganizadas e inconsistentes. Seu objetivo é diagnosticar, limpar, cruzar e resumir esses dados usando **Python e Pandas no Google Colab**.

---

## 🚀 Passo a Passo para Iniciar a Aula

### 1️⃣ Prepare os arquivos no seu computador
1. Baixe e **extraia (descompacte)** o arquivo `data_cleaning_manipulation.zip` fornecido na plataforma.
2. Localize os dois arquivos dentro da pasta `data/`:
   - `sales_data.csv`
   - `product_inventory.xlsx`

### 2️⃣ Abra o Google Colab e suba os arquivos
1. Clique no botão azul **"Open in Colab"** acima (ou acesse [colab.research.google.com](https://colab.research.google.com) e importe o arquivo `Data_Cleaning_and_Manipulation_Activity.ipynb`).
2. Clique em **Arquivo > Salvar uma cópia no Drive** para garantir que suas alterações fiquem salvas.
3. No menu lateral esquerdo do Colab, clique no ícone de **Pasta (📁)**.
4. Clique no botão **Fazer upload para o armazenamento da sessão** (ícone de folha com seta para cima) e envie os arquivos `sales_data.csv` e `product_inventory.xlsx`.

> ⚠️ **Atenção ao Caminho dos Arquivos:** Como você subiu os arquivos direto na raiz do Colab, lembre-se de alterar o caminho na **Tarefa 1** de `'../data/sales_data.csv'` para **`'sales_data.csv'`** (e o mesmo para `'product_inventory.xlsx'`).

---

## 📋 Roteiro das 5 Tarefas do Laboratório

| Tarefa | Objetivo | Principais Métodos Pandas |
| :--- | :--- | :--- |
| **Tarefa 1** | Importar CSV e Excel e inspecionar estrutura e tipos | `pd.read_csv()`, `pd.read_excel()`, `.info()`, `.head()` |
| **Tarefa 2** | Preencher preço ausente com a média e padronizar chaves | `.fillna()`, `.mean()`, `.rename()` |
| **Tarefa 3** | Cruzar vendas com catálogo de produtos | `pd.merge(..., how='left')` |
| **Tarefa 4** | Calcular total de quantidade e preço por produto | `.groupby()`, `.agg()` |
| **Tarefa 5** | Criar matriz de vendas por produto e data | `.pivot_table()` |

---

## 💡 Dicas Rápidas para o Google Colab
- **Atalho de execução:** Use `Shift + Enter` para rodar a célula atual e ir para a próxima.
- **Copiar caminho:** Se der `FileNotFoundError`, clique nos 3 pontinhos (`⋮`) ao lado do arquivo no menu esquerdo do Colab e escolha **Copiar caminho**.
- **Sessão temporária:** Se o Colab desconectar por inatividade, basta fazer o upload dos dois arquivos novamente no painel lateral.
