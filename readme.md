<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=220&color=0:09090B,50:172554,100:2563EB&text=INVENTORY%20INTELLIGENCE&fontColor=FFFFFF&fontSize=38&fontAlignY=45&desc=STOCK%20ANALYTICS%20%7C%20PRODUCT%20PROFITABILITY%20%7C%20BUSINESS%20INTELLIGENCE&descAlignY=65&descSize=11&animation=fadeIn" width="100%"/>

# INVENTORY INTELLIGENCE
### Stock Management & Product Profitability Analytics

**Transformando dados de estoque em inteligência financeira e operacional.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

</div>

---

## 01 / Executive Summary

O **Inventory Intelligence** é um projeto de análise de dados aplicado à gestão de estoque e ao desempenho financeiro de produtos.

A solução utiliza Python e Pandas para realizar o tratamento, a padronização e a transformação dos dados, calculando indicadores de receita, custos e lucratividade. Posteriormente, os dados tratados são utilizados na construção de visualizações exploratórias com Matplotlib e de um dashboard interativo no Power BI.

O objetivo é transformar informações operacionais de estoque em indicadores que permitam avaliar a rentabilidade dos produtos e apoiar decisões relacionadas à gestão de recursos.

### Objetivos estratégicos

- Analisar a quantidade disponível por produto.
- Calcular a receita potencial do estoque.
- Identificar o custo total dos produtos.
- Mensurar o lucro estimado por produto.
- Comparar a rentabilidade entre itens.
- Identificar produtos com maior contribuição financeira.
- Desenvolver indicadores para acompanhamento do estoque.

---

## 02 / Technology Stack

| Tecnologia | Aplicação |
|---|---|
| Python | Processamento e análise de dados |
| Pandas | Limpeza, transformação e manipulação |
| Matplotlib | Visualização exploratória |
| Power BI | Dashboard e indicadores interativos |
| CSV | Armazenamento e transferência dos dados tratados |

### Arquitetura da solução

```text
          RAW DATA
              |
              v
       DATA CLEANING
              |
              v
       PYTHON / PANDAS
              |
              v
      FINANCIAL METRICS
              |
        +-----+-----+
        |           |
        v           v
    MATPLOTLIB     CSV
        |           |
        |           v
        |        POWER BI
        |           |
        +-----+-----+
              |
              v
      BUSINESS INSIGHTS
```

---

## 03 / Data Structure

A base de dados contém informações sobre produtos, quantidades em estoque, preços de venda e custos unitários.

| Campo | Descrição | Tipo esperado |
|---|---|---|
| `produto` | Nome ou identificação do produto | Texto |
| `quantidade` | Quantidade disponível em estoque | Numérico |
| `preco` | Preço unitário de venda | Decimal |
| `custo` | Custo unitário do produto | Decimal |

### Estrutura analítica

Os dados permitem relacionar o volume disponível de cada produto com seu respectivo preço de venda e custo unitário.

Essa estrutura possibilita a construção de indicadores financeiros e comparações de desempenho entre produtos.

---

## 04 / Data Cleaning & Transformation

Antes da análise, os dados passam por um processo de preparação para garantir consistência e compatibilidade com os cálculos.

### Tratamentos realizados

- Remoção de símbolos monetários, como `R$`.
- Remoção de espaços desnecessários.
- Padronização de separadores decimais.
- Conversão de valores para tipos numéricos.
- Padronização das informações.
- Preparação da base para visualização no Power BI.

### Exemplo de transformação

```python
import pandas as pd

df = pd.read_csv("dados.csv")

df["preco"] = (
    df["preco"]
    .astype(str)
    .str.replace("R$", "", regex=False)
    .str.replace(" ", "", regex=False)
    .str.replace(",", ".", regex=False)
    .astype(float)
)
```

*Exemplo ilustrativo: o tratamento de `custo` e `quantidade` também deve respeitar seus respectivos formatos de origem.*

---

## 05 / Financial Intelligence — KPIs

O projeto calcula indicadores financeiros para avaliar o desempenho econômico dos produtos disponíveis em estoque.

### 5.1 — Receita Potencial

Representa o valor financeiro estimado caso todas as unidades disponíveis sejam vendidas pelo preço cadastrado.

```python
df["valor_total"] = df["quantidade"] * df["preco"]
```

### 5.2 — Custo Total

Representa o custo associado à quantidade de produtos disponíveis.

```python
df["custo_total"] = df["quantidade"] * df["custo"]
```

### 5.3 — Lucro Potencial

Diferença entre a receita potencial e o custo total dos produtos.

```python
df["lucro"] = df["valor_total"] - df["custo_total"]
```

### 5.4 — Margem Bruta

Indicador complementar para avaliar a participação do lucro na receita.

```python
df["margem"] = (
    df["lucro"] / df["valor_total"]
) * 100
```

*O cálculo da margem exige tratamento de receitas iguais a zero.*

### Indicadores estratégicos

| Indicador | Finalidade |
|---|---|
| Receita potencial | Avaliar o valor de venda do estoque |
| Custo total | Mensurar o investimento associado aos produtos |
| Lucro potencial | Identificar o resultado financeiro estimado |
| Lucro por produto | Comparar a rentabilidade individual |
| Margem bruta | Avaliar a eficiência financeira dos produtos |
| Quantidade em estoque | Monitorar a disponibilidade de itens |

**Nota metodológica:** receita e lucro calculados a partir da quantidade em estoque representam valores potenciais, não vendas efetivamente realizadas. O resultado também não considera despesas operacionais, impostos ou outros custos indiretos.

---

## 06 / Product Performance Analytics

A análise consolidada por produto permite identificar diferenças de desempenho financeiro e operacional.

### Principais análises

- Comparação da quantidade disponível por produto.
- Ranking de receita potencial.
- Ranking de lucro potencial.
- Comparação entre preço e custo unitário.
- Identificação de produtos com maior margem.
- Análise de concentração do valor financeiro em estoque.

### Agrupamento por produto

```python
resultado = (
    df.groupby("produto")
    [["quantidade", "valor_total", "custo_total", "lucro"]]
    .sum()
    .reset_index()
)
```

Essa consolidação permite comparar os resultados financeiros de cada produto e identificar aqueles que representam maior contribuição para o valor total do estoque.

---

## 07 / Data Visualization — Python

As visualizações exploratórias foram desenvolvidas com Matplotlib para facilitar a interpretação dos indicadores.

### Visualizações implementadas

| Visualização | Objetivo |
|---|---|
| Quantidade por produto | Comparar disponibilidade |
| Receita por produto | Identificar maior valor potencial de venda |
| Lucro por produto | Comparar contribuição financeira |

Os gráficos permitem identificar padrões, diferenças de desempenho e oportunidades de investigação.

---

## 08 / Power BI Dashboard

O dashboard interativo consolida os principais indicadores de estoque e rentabilidade em uma interface visual.

### Indicadores disponíveis

- Receita potencial total.
- Custo total do estoque.
- Lucro potencial total.
- Lucro por produto.
- Ranking de produtos.
- Filtros dinâmicos para segmentação.

### Objetivo gerencial

Facilitar o acompanhamento do desempenho financeiro dos produtos e permitir que os indicadores sejam explorados de forma dinâmica.

**Preview:** [ADICIONAR IMAGEM DO DASHBOARD]

---

## 09 / Business Questions

O projeto foi desenvolvido para responder às seguintes perguntas de negócio:

1. Qual é o valor potencial de venda do estoque atual?
2. Qual é o custo total associado aos produtos?
3. Quais produtos apresentam maior lucro potencial?
4. Quais produtos possuem maior margem bruta?
5.
