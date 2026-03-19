<p align="center"> 
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn"/>
  <img src="https://img.shields.io/badge/XGBoost-102030?style=for-the-badge&logo=xgboost&logoColor=white" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
</p>

# Detecção de Fraudes em Transações Financeiras Utilizando Aprendizado de Máquina

## 📌 Sobre o Projeto
Este projeto tem como objetivo o desenvolvimento e a avaliação de modelos de aprendizado de máquina voltados à detecção de fraudes em transações financeiras.

Um dos principais desafios abordados consiste no elevado desbalanceamento de classes presente no conjunto de dados, no qual as transações fraudulentas representam aproximadamente **0,17%** do total. Tal característica compromete a eficácia de métodos estatísticos tradicionais, tornando necessária a aplicação de técnicas de **aprendizado supervisionado** capazes de capturar padrões complexos associados a comportamentos fraudulentos.

**Autores:**  
- Brendo Mota Botelho Custódio  
- Rafael Medeiros Santos  

---

## ⚙️ Metodologia
O desenvolvimento do projeto foi estruturado nas seguintes etapas:

### 1. Análise e Preparação dos Dados
- Carregamento do dataset  
- Análise exploratória dos dados (EDA)  
- Normalização das variáveis `Time` e `Amount` utilizando o método `StandardScaler`  

### 2. Balanceamento de Classes
Devido à significativa desproporção entre as classes, foi aplicada a técnica **SMOTE (Synthetic Minority Over-sampling Technique)** exclusivamente sobre os dados de treinamento, evitando vazamento de dados (*data leakage*).

### 3. Treinamento dos Modelos
Foram avaliados os seguintes algoritmos de classificação:

- Naive Bayes  
- Support Vector Machines (SVM)  
- Redes Neurais Multicamadas (MLP)  
- Random Forest (Bagging)  
- XGBoost (Boosting)  

### 4. Avaliação dos Modelos
A avaliação foi realizada utilizando os dados originais desbalanceados, com o objetivo de simular um cenário real de aplicação.

---

## 📊 Resultados e Comparação dos Modelos

| Modelo           | AUC-ROC | Precision | Recall | F1-Score |
|-----------------|--------|----------|--------|----------|
| Naive Bayes     | 0.964  | 0.05     | 0.88   | 0.10     |
| SVM             | 0.980  | 0.08     | 0.92   | 0.15     |
| MLP             | 0.969  | 0.69     | 0.80   | 0.74     |
| XGBoost         | 0.979  | 0.73     | 0.89   | 0.80     |
| Random Forest   | 0.969  | 0.81     | 0.81   | 0.81     |

---

## 📈 Conclusões e Implicações de Negócio

### ⚠️ Impacto dos Falsos Positivos
Os modelos **Naive Bayes** e **SVM** apresentaram valores de *precision* extremamente baixos (0.05 e 0.08). Em um contexto real, isso implicaria em um alto número de bloqueios indevidos de clientes legítimos, comprometendo significativamente a experiência do usuário.

### 🏆 Melhor Equilíbrio: Random Forest
Os modelos **MLP**, **Random Forest** e **XGBoost** demonstraram desempenho consistente, com *F1-Score* superior a 0.74.  

O modelo **Random Forest** destacou-se por apresentar o melhor equilíbrio entre *precision* e *recall*, alcançando:
- **Precision:** 81%  
- **F1-Score:** 81%  

Esse resultado indica alta confiabilidade na identificação de fraudes, sendo uma escolha adequada para sistemas que priorizam a redução de falsos positivos e a eficiência operacional.

### 🔍 Melhor Capacidade de Detecção: XGBoost
O modelo **XGBoost** apresentou o maior *recall* (89%), demonstrando elevada capacidade de identificar transações fraudulentas.

Este modelo é mais indicado em cenários onde o objetivo principal é **maximizar a detecção de fraudes**, mesmo que isso implique em um aumento moderado de falsos positivos.

---

## 🚀 Execução do Projeto

Para executar o projeto localmente, siga os passos abaixo:

1. Certifique-se de que todas as dependências necessárias estão instaladas (conforme indicado no início do notebook).
2. Realize o download do dataset disponível no Kaggle:  
   https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
3. Execute o notebook e faça o upload do arquivo `creditcard.csv` quando solicitado.

---

## 📌 Considerações Finais
Este projeto demonstra a importância da escolha adequada de métricas e modelos em problemas altamente desbalanceados, especialmente em aplicações críticas como detecção de fraudes financeiras. A análise comparativa evidencia que diferentes modelos podem ser mais adequados dependendo da estratégia de negócio adotada.
