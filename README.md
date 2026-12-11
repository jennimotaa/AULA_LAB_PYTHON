# 🔧 Lab Python 01: Limpeza e Manipulação de Dados com Pandas

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jennimotaa/AULA_LAB_PYTHON/blob/main/Lab_Python_01_Limpeza_e_Manipulacao_Dados.ipynb)

> **Missão do Dia:** Você acaba de assumir como **Mecânico(a) de Dados** em uma empresa de varejo! O relatório mensal de vendas está falhando porque é alimentado por planilhas desorganizadas e inconsistentes. Seu objetivo é diagnosticar, limpar, cruzar e resumir esses dados usando **Python e Pandas no Google Colab**.

---

## 🎯 Objetivos de Aprendizagem

Ao final deste laboratório, você será capaz de:
- Enviar arquivos locais (`CSV` e `Excel`) para o ambiente do **Google Colab** e trabalhar com caminhos de arquivo.
- Importar conjuntos de dados e inspecionar estrutura, tipos e valores nulos com **Pandas**.
- Tratar valores ausentes (`NaN`) e padronizar nomes de colunas para garantir consistência.
- Cruzar tabelas usando chaves em comum com `pd.merge()`.
- Gerar resumos agregados com `.groupby()` e `.agg()` e matrizes com `.pivot_table()`.

---

## 🚀 Passo a Passo para Começar

### 1. Prepare os arquivos no seu computador
1. Baixe e **extraia (descompacte)** o arquivo `data_cleaning_manipulation.zip` fornecido na aula.
2. Localize os arquivos `sales_data.csv` e `product_inventory.xlsx` dentro da pasta `data/`.

### 2. Abra o notebook no Google Colab e faça o upload
1. Clique no botão **Open in Colab** no topo deste `README.md` (ou abra o notebook diretamente no Google Colab).
2. Vá em **Arquivo > Salvar uma cópia no Drive** para manter seu progresso salvo.
3. No menu lateral esquerdo do Colab, clique no ícone de **Pasta (`📁`)**.
4. Clique no ícone **Fazer upload para o armazenamento da sessão** (folha com seta para cima) e selecione `sales_data.csv` e `product_inventory.xlsx` do seu computador.
5. **Atenção ao caminho:** Como os arquivos foram enviados para a raiz do ambiente do Colab, use `'sales_data.csv'` e `'product_inventory.xlsx'` na importação (em vez de `'../data/...'`). Caso precise, clique nos três pontinhos (`⋮`) ao lado do arquivo e escolha **Copiar caminho**.

---

## 📋 Resumo das 5 Tarefas do Laboratório

| Tarefa | O que você vai fazer | Principais Recursos do Pandas |
| :--- | :--- | :--- |
| **Tarefa 1** | Importar os dois arquivos e inspecionar estrutura, colunas e nulos | `pd.read_csv()`, `pd.read_excel()`, `.info()`, `.head()` |
| **Tarefa 2** | Preencher valor ausente em `Price` e padronizar nome da coluna de ID | `.fillna()`, `.mean()`, `.rename()` |
| **Tarefa 3** | Cruzar os dados de vendas com o inventário de produtos | `pd.merge(..., on=..., how='left')` |
| **Tarefa 4** | Agrupar por produto e somar quantidades e preços | `.groupby()`, `.agg()` |
| **Tarefa 5** | Montar tabela dinâmica com produtos nas linhas e datas nas colunas | `.pivot_table()`, `.fillna('')` |

---

## ✅ Checklist Antes de Encerrar

- [ ] Fiz o upload de `sales_data.csv` e `product_inventory.xlsx` no Google Colab.
- [ ] Inspecionei os dados e identifiquei o valor ausente e a diferença no nome da coluna de ID.
- [ ] Limpei e padronizei os dados sem perder registros de vendas.
- [ ] Executei o `merge`, o `groupby` e a `pivot_table` com sucesso.
- [ ] Baixei minha cópia do `.ipynb` (`Arquivo > Fazer download > Fazer download do .ipynb`) e respondi à autoavaliação **DA-FM-TUC-AS5** no Canvas.
