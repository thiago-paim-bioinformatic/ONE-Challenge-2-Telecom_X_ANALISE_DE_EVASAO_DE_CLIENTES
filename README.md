# 📈 Análise de Evasão de Clientes (Churn) – TelecomX

## 🎯 Objetivo da Análise

Este projeto tem como objetivo analisar os dados de clientes da **TelecomX** com foco na identificação de padrões que levam à evasão (churn). A partir da análise exploratória e tratamento dos dados, busca-se compreender os fatores que influenciam a saída dos clientes e propor estratégias para aumentar a retenção.

---

## 🛠️ Ferramentas Utilizadas

Durante o desenvolvimento da análise, utilizou-se a linguagem `python`, com as seguintes ferramentas e bibliotecas:

- **Pandas**: Para importação, estruturação e tratamento dos dados.
- **Plotly**: Para criação de visualizações interativas (gráficos de barras e boxplots).
- **Matplotlib** e **Seaborn**: para visualização de dados.
- **Jupyter Notebook**: Ambiente de desenvolvimento para execução dos scripts.

---

## 🧪 Etapas da Análise

### 1. Limpeza e Tratamento de Dados

- Importação dos dados no formato `.json` utilizando `pandas`.
- Normalização das colunas aninhadas com `pd.json_normalize`.
- Tratamento de valores ausentes e exclusão de registros inconsistentes.
- Criação de variáveis derivadas, como `Contas_Diarias`, a partir de `account.Charges.Monthly`.

### 2. Análise Exploratória

- Cálculo de medidas de tendência central para variáveis numéricas.
- Avaliação da proporção de classes das variáveis categóricas em relação à variável `Churn`.
- Visualização dos dados com gráficos interativos para identificar padrões relevantes.

---

## 📌 Linguagem Utilizada

Todo o projeto foi desenvolvido utilizando a linguagem **Python**, por sua versatilidade e ampla gama de bibliotecas voltadas à ciência de dados.

---
