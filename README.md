<p align="center"> 
<img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
<img src="https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
<img src="https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn"/>
<img src="https://img.shields.io/badge/XGBoost-102030?style=for-the-badge&logo=xgboost&logoColor=white" alt="XGBOOST"/>
<img src="https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white" alt=" Pandas"/>
</p>



# Detecção de Fraudes em Transações Financeiras usando Aprendizado de Máquina

## Sobre o Projeto
O objetivo deste projeto é desenvolver e avaliar modelos de aprendizado de máquina para a detecção de fraudes em transações financeiras. O desafio principal enfrentado é o alto desbalanceamento de classes, uma vez que casos de fraude representam apenas 0,17% do volume massivo total de transações dos dados analisados. Métodos estatísticos tradicionais costumam falhar ao capturar os padrões complexos dos fraudadores, o que justifica a aplicação de Aprendizado Supervisionado.

**Autores:** Brendo Mota Botelho Custódio e Rafael Medeiros Santos.

## Metodologia
O fluxo de trabalho foi dividido nas seguintes etapas:

* **Análise e Preparação:** Foi realizada a carga dos dados, a análise exploratória e a normalização das features `Time` e `Amount` utilizando o `StandardScaler`.
* **Balanceamento de Dados:** Para lidar com a disparidade entre transações normais e fraudes, aplicamos a técnica SMOTE (Synthetic Minority Over-sampling Technique) estritamente nos dados de treino.
* **Treinamento:** Foram testados cinco algoritmos de classificação diferentes: Naive Bayes, Support Vector Machines (SVM), Redes Neurais Multicamadas (MLP), Random Forest (Bagging) e XGBoost (Boosting).
* **Avaliação:** O teste dos modelos foi realizado nos dados originais desbalanceados, a fim de simular as condições precisas de um cenário de uso real.

## Resultados e Comparativo dos Modelos
Ao focar na detecção de fraude, o comparativo de performance revelou os seguintes resultados das métricas de negócio:

| Modelo | AUC-ROC | Precision | Recall | F1-Score |
|---|---|---|---|---|
| **Naive Bayes** | 0.964 | 0.05 | 0.88 | 0.10 |
| **SVM** | 0.980 | 0.08 | 0.92 | 0.15 |
| **MLP** | 0.969 | 0.69 | 0.80 | 0.74 |
| **XGBoost** | 0.979 | 0.73 | 0.89 | 0.80 |
| **Random Forest** | 0.969 | 0.81 | 0.81 | 0.81 |

## Conclusões e Decisão de Negócio

* **Cuidado com os Falsos Positivos:** Os modelos Naive Bayes e SVM apresentaram uma Precision muito baixa (0.05 e 0.08, respectivamente). Em um cenário real de banco, isso significaria que para cada 100 alertas gerados pelo modelo SVM, 92 seriam clientes legítimos que teriam seus cartões bloqueados por engano.
* **Vencedor em Equilíbrio (Random Forest):** Os modelos MLP, Random Forest e XGBoost apresentaram excelente equilíbrio, alcançando F1-Score superior a 0.74. O **Random Forest** foi o grande vencedor em equilíbrio, oferecendo a melhor Precisão (81%) junto do melhor F1-Score (81%). Quando este modelo acusa uma fraude, sua previsão é confiável em 81% das vezes, sendo a escolha ideal para direcionar alertas à investigação humana, minimizando o atrito com clientes normais.
* **Vencedor em Detecção Extrema (XGBoost):** O modelo **XGBoost** obteve a melhor taxa de identificação de fraudes do grupo, com um Recall de 89%. Se a estratégia primordial de negócio exigir não deixar passar fraudes sob nenhuma hipótese, mesmo ao custo de um volume ligeiramente maior de falsos positivos, o XGBoost é a escolha correta.

## Executando o Projeto Localmente
1. Certifique-se de que possui os pacotes listados no início do código instalados.
2. Faça o download manual do Credit Card Fraud Detection Dataset através do Kaggle (disponível em `https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud`).
3. O notebook solicitará o upload do arquivo `creditcard.csv` no início da execução da análise exploratória.
