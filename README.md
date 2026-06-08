# 🌱 Classificação de Risco Ambiental em Propriedades Agrícolas utilizando Machine Learning

## 📌 Sobre o Projeto

Este projeto foi desenvolvido como parte da **Global Solution – Data Science & Analytics** da FIAP.

O objetivo é construir um pipeline completo de Ciência de Dados capaz de identificar propriedades agrícolas com potencial **alto risco ambiental**, utilizando informações relacionadas ao consumo de recursos naturais, produtividade agrícola e utilização de insumos químicos.

A solução utiliza técnicas de análise exploratória de dados (EDA), engenharia de atributos, Machine Learning e persistência de modelos para simular um cenário real de monitoramento ambiental baseado em dados agrícolas.

---

## 🎯 Objetivo

Desenvolver um modelo de classificação capaz de identificar propriedades agrícolas com potencial impacto ambiental elevado, auxiliando processos de:

* Agricultura Inteligente;
* Gestão Sustentável dos Recursos Hídricos;
* Monitoramento Ambiental;
* Apoio à Tomada de Decisão;
* Agricultura de Precisão.

---

## 🌎 Contexto

O crescimento da agricultura moderna exige ferramentas capazes de monitorar o uso de recursos naturais e identificar possíveis riscos ambientais.

Neste projeto foram utilizados dados relacionados a:

* Consumo de água;
* Utilização de fertilizantes;
* Utilização de pesticidas;
* Produtividade agrícola;
* Área cultivada;
* Tipo de solo;
* Tipo de irrigação;
* Índices ambientais;
* Informações obtidas por monitoramento orbital.

A partir desses dados foi construída uma nova variável alvo (**RISCO_AMBIENTAL_NOVO**) baseada em critérios ambientais e estatísticos.

---

## 🧠 Regra de Negócio da Target

O dataset disponibilizado possuía uma variável chamada `RISCO_AMBIENTAL`, porém sem explicação sobre sua construção.

Por esse motivo foi criada uma nova variável denominada:

```python
RISCO_AMBIENTAL_NOVO
```

Uma propriedade é classificada como **Alto Risco Ambiental (1)** quando apresenta pelo menos uma das seguintes condições:

### Regra 1

* Consumo de água acima da mediana;
* Uso de pesticidas acima da mediana.

### Regra 2

* Uso de fertilizantes acima da mediana;
* Produtividade abaixo da mediana.

Caso nenhuma dessas condições seja atendida:

```python
RISCO_AMBIENTAL_NOVO = 0
```

A utilização da mediana torna a regra mais robusta contra outliers e garante uma classificação baseada na distribuição real dos dados.

---

## 📊 Etapas do Projeto

### 1️⃣ Compreensão dos Dados

* Leitura do dataset
* Estrutura das variáveis
* Identificação de tipos de dados
* Verificação de valores ausentes

### 2️⃣ Análise Exploratória (EDA)

Foram realizadas análises gráficas para compreender os padrões dos dados:

* Distribuição do risco ambiental
* Histograma de produtividade
* Histograma de consumo de água
* Boxplots por classe de risco
* Heatmap de correlação

### 3️⃣ Data Wrangling

* Tratamento de valores ausentes
* Identificação de outliers utilizando IQR
* Preparação das variáveis para modelagem

### 4️⃣ Feature Engineering

* Criação da variável target
* Encoding de variáveis categóricas
* Padronização dos atributos numéricos

### 5️⃣ Modelagem

Foram treinados e comparados três algoritmos de Machine Learning:

* Logistic Regression
* Gaussian Naive Bayes
* Random Forest Classifier

---

## 📈 Métricas Utilizadas

Os modelos foram avaliados através das seguintes métricas:

* Accuracy
* Precision
* Recall
* F1-Score
* Classification Report
* Matriz de Confusão

Especial atenção foi dada aos **Falsos Negativos**, por representarem propriedades classificadas incorretamente como baixo risco ambiental.

---

## 🚀 Deploy Simples

O projeto também contempla uma simulação de deploy utilizando:

```python
joblib
```

Etapas implementadas:

* Treinamento do modelo
* Exportação do modelo para arquivo `.pkl`
* Carregamento do modelo salvo
* Criação de uma nova fazenda fictícia
* Predição utilizando o modelo carregado
* Interpretação do resultado

---

## 🛠 Tecnologias Utilizadas

### Linguagem

* Python 3

### Bibliotecas

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib

### Ambiente

* Jupyter Notebook

---

## 📂 Estrutura do Projeto

```text
📁 projeto-risco-ambiental
│
├── GS_DataScience_Nota_Maxima.ipynb
├── dataset_agricultura.csv
├── modelo_risco_ambiental.pkl
├── README.md
│
└── imagens/
```

---

## 💡 Possíveis Evoluções

O projeto pode ser expandido utilizando:

* Dados reais de satélite
* Séries temporais
* Deep Learning
* Visão Computacional
* Dados meteorológicos em tempo real
* Integração com APIs geoespaciais

---

## 👨‍💻 Autor

### Gabriel Ramos

Estudante de Data Science & Artificial Intelligence

GitHub:

https://github.com/gabrielramos1403

---

## 📜 Licença

Projeto desenvolvido para fins acadêmicos e educacionais.
