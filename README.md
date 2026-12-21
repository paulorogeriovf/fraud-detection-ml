# Fraud Detection ML

Projeto de Machine Learning desenvolvido em Python para detecção de fraudes em transações de cartão de crédito, utilizando técnicas de classificação, análise de dados e inteligência artificial.

## Objetivo

Desenvolver e avaliar modelos de Machine Learning capazes de identificar transações fraudulentas em uma base de dados altamente desbalanceada, priorizando métricas como Recall, Precision e F1-Score em vez de utilizar somente a acurácia.

O projeto busca compreender como diferentes algoritmos se comportam diante de um problema real de classificação e como a escolha do limiar de decisão influencia a identificação de fraudes.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Jupyter Notebook
- Google Colab

## Base de dados

Foi utilizado o dataset público de transações de cartão de crédito disponibilizado pelo Google:

[Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

A base apresenta um forte desbalanceamento entre transações legítimas e fraudulentas, com aproximadamente 0,17% de fraudes.

## Metodologia

O desenvolvimento contempla as seguintes etapas:

1. **Análise exploratória:** investigação da estrutura dos dados e distribuição das classes.
2. **Pré-processamento:** transformação de variáveis, padronização e divisão dos dados em treino e teste.
3. **Treinamento:** implementação e comparação de diferentes algoritmos de classificação.
4. **Avaliação:** análise de Recall, Precision, F1-Score, ROC-AUC e curvas Precision-Recall.
5. **Otimização:** ajuste do limiar de decisão e busca de hiperparâmetros.
6. **Explicabilidade:** utilização de SHAP para interpretar as previsões dos modelos.

## Modelos de Machine Learning

Os seguintes algoritmos serão avaliados:

- Logistic Regression
- Random Forest
- XGBoost

## Resultados

Os resultados serão apresentados após a execução dos experimentos, incluindo a comparação das métricas de cada modelo e a justificativa para a escolha do modelo final.

## Ambiente de desenvolvimento

O projeto está sendo desenvolvido em etapas, utilizando diferentes ambientes:

- **Google Colab:** ambiente utilizado para o desenvolvimento inicial, experimentação e treinamento dos modelos por meio de notebooks Jupyter.
- **Ambiente local (Python):** implementação planejada para execução e desenvolvimento diretamente na máquina local, utilizando Visual Studio Code e Jupyter Notebook.

O objetivo é manter as implementações organizadas e reproduzíveis, utilizando o mesmo conjunto de dados e metodologia.

---

Projeto desenvolvido como desafio prático de Machine Learning, com foco em análise de dados, classificação e detecção de fraudes.
## Executar no Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/paulorogeriovf/fraud-detection-ml/blob/main/notebooks/fraud_detection.ipynb)