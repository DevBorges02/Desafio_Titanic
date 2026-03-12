# 🚢 Titanic Survival Prediction

Projeto de Machine Learning utilizando o famoso dataset do Titanic (Kaggle).

## 📌 Objetivo

Desenvolver um modelo de classificação capaz de prever a sobrevivência dos passageiros com base em características como:

- Sexo
- Classe social
- Idade
- Número de familiares a bordo
- Valor da passagem
- Porto de embarque

---

## 🔎 Etapas do Projeto

### 1️⃣ Análise Exploratória (EDA)
- Taxa de sobrevivência por sexo
- Influência da classe social
- Análise por faixa etária
- Impacto do valor da passagem
- Cruzamento entre variáveis (Sex + Pclass)

### 2️⃣ Pré-processamento
- Remoção de colunas irrelevantes
- Tratamento de valores nulos (Age com mediana)
- Codificação de variáveis categóricas (Sex e Embarked)
- Separação entre treino e teste

### 3️⃣ Modelagem
- Algoritmo utilizado: Regressão Logística
- Separação treino/teste (80/20)
- Avaliação com matriz de confusão

---

## 📊 Resultados

- **Acurácia:** 81%
- Modelo apresenta bom equilíbrio entre precisão e recall.
- Principais variáveis identificadas:
  - Sexo (fator mais influente)
  - Classe social
  - Idade

---

## 🛠 Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 📁 Estrutura do Projeto

DESAFIO_TITANIC
│
├── data/
│ └── train.csv
│
├── notebook/
│ └── Analise_Titanic.ipynb
│
└── README.md


---

## 🚀 Próximos Passos

- Testar modelos mais avançados (Random Forest, XGBoost)
- Feature Engineering adicional
- Validação cruzada

---

## 📚 Dataset

Dataset disponível no Kaggle:
https://www.kaggle.com/competitions/titanic