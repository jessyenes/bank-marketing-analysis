# 📊 Análise de Campanha de Marketing Bancário

## 🎯 Objetivo

Este projeto apresenta uma análise exploratória de dados de uma campanha de marketing bancário.

O objetivo é compreender o perfil dos clientes e identificar características relacionadas à adesão à campanha, gerando informações que possam apoiar estratégias de segmentação e melhorar a taxa de conversão.

---

## 📁 Base de dados

A base utilizada foi obtida no Kaggle e contém informações relacionadas a:

- idade;
- profissão;
- estado civil;
- escolaridade;
- saldo bancário;
- empréstimos e financiamento;
- histórico de contato;
- duração da ligação;
- resultado da campanha;
- adesão ao produto oferecido.

A base analisada possui:

- **45.211 registros**
- **17 variáveis**

---

## 🔎 Etapas realizadas

- Importação e inspeção dos dados;
- Renomeação das variáveis;
- Verificação de valores ausentes;
- Verificação de registros duplicados;
- Análise da variável de adesão;
- Criação de visualizações;
- Identificação dos primeiros insights de negócio.

---

## 📊 Primeiro resultado

![Adesão à campanha](imagens/adesao_campanha.png)

A análise inicial mostrou que:

- **88,3% dos clientes não aderiram à campanha;**
- **11,7% dos clientes aderiram à campanha.**

Esse resultado demonstra um forte desbalanceamento entre as classes e indica uma oportunidade para melhorar a segmentação dos clientes abordados.

---

## 💡 Insight inicial

A baixa taxa de adesão sugere que a campanha foi direcionada para muitos clientes com baixa probabilidade de contratação.

Nas próximas etapas, serão analisadas variáveis como profissão, escolaridade, idade, saldo bancário, canal de contato e mês da campanha, buscando identificar os grupos com maior potencial de conversão.

---

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

---

## 📂 Estrutura do projeto

```text
Bank_Analysis/
│
├── data/
├── notebooks/
│   └── analise_bank_marketing.ipynb
├── imagens/
│   └── adesao_campanha.png
├── README.md
├── requirements.txt
└── .gitignore