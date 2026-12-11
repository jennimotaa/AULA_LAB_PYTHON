# 🌟 Desafio Extra Opcional de Fim de Semana: Limpeza e Análise de Pedidos de E-commerce

> ⚠️ **AVISO IMPORTANTE:** Esta atividade é **100% OPCIONAL** e **não faz parte** do laboratório oficial da Generation (`DA-FM-TUC-AS5`). Faça apenas se tiver tempo livre e quiser treinar mais Pandas no fim de semana!

---

## 🎯 Objetivo do Desafio

Praticar por conta própria a leitura de dados, identificação de problemas, tratamento de valores ausentes, padronização de texto/colunas e resumos com `groupby` e `pivot_table` em um cenário diferente do laboratório.

---

## 🚀 Como Rodar no Google Colab

1. Abra um novo notebook no **Google Colab** (`colab.research.google.com`).
2. Copie e cole a **Célula 1 (Gerador de Dados do Desafio)** abaixo e execute com `Shift + Enter`. Ela vai criar dois arquivos de teste na sua sessão (`pedidos_loja.csv` e `categorias_itens.csv`) para você treinar sem depender de nenhum arquivo da aula oficial.
3. Em seguida, resolva os **4 desafios** nas próximas células!

---

### Célula 1 — Gerador de Dados do Desafio (Copie e Rode)

```python
import pandas as pd

# Cria CSV 1: pedidos_loja.csv
pedidos_csv = """id_pedido,cod_item,qtd,valor_total,data_pedido,status
1001,A1,2,120.0,2026-05-01,Pago
1002,B2,1,,2026-05-01,Pago
1003,C3,4,80.0,2026-05-02,Cancelado
1004,A1,1,60.0,2026-05-03,Pago
1005,D4,3,150.0,2026-05-03,Pago
1006,B2,2,90.0,2026-05-04,Pago
"""
with open("pedidos_loja.csv", "w", encoding="utf-8") as f:
    f.write(pedidos_csv)

# Cria CSV 2: categorias_itens.csv
categorias_csv = """codItem,nome_item,departamento
A1,Fone Bluetooth,Eletronicos
B2,Garrafa Termica,Casa
C3,Cabo USB-C,Eletronicos
D4,Mochila Urbana,Acessorios
"""
with open("categorias_itens.csv", "w", encoding="utf-8") as f:
    f.write(categorias_csv)

print("Arquivos pedidos_loja.csv e categorias_itens.csv criados com sucesso!")
```

---

## 🧩 Seus 4 Desafios Opcionais

### Desafio 1 — Inspeção Inicial
- Carregue `pedidos_loja.csv` e `categorias_itens.csv` usando `pd.read_csv()`.
- Use `.info()` e `.head()` para descobrir:
  1. Qual coluna tem valor ausente (`NaN`)?
  2. Como estão escritos os nomes das colunas de código do item em cada tabela?

### Desafio 2 — Limpeza e Padronização
- Preencha o valor ausente de `valor_total` em `pedidos_loja` usando a **média** da coluna com `.fillna(...)` e `.mean()`.
- Padronize o nome da coluna de código do item (`cod_item` ou `codItem`) para que ambas as tabelas tenham o mesmo nome.
- *(Bônus)* Filtre apenas os pedidos com `status == 'Pago'` antes de seguir para a análise, salvando em um novo DataFrame `pedidos_pagos`.

### Desafio 3 — Cruzamento e Resumo por Departamento
- Faça um `pd.merge()` entre `pedidos_pagos` e `categorias_itens` pela coluna de código do item.
- Agrupe por `departamento` usando `.groupby()` e `.agg()` para calcular a soma de `qtd` e `valor_total`.

### Desafio 4 — Matriz de Quantidade por Item e Data
- Monte uma `pivot_table` tendo `nome_item` nas linhas (`index`), `data_pedido` nas colunas (`columns`) e `qtd` nos valores (`values`), somando com `aggfunc='sum'` e preenchendo vazios com `''`.

---

## 💡 Dica Final
Se travar em algum método, consulte a documentação do Pandas ou teste pequenas partes do código em células separadas. O objetivo aqui é experimentar sem pressão de nota!
```