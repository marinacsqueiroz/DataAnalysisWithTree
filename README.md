# Previsão de sobrevivência em hepatite com Árvore de Decisão e Random Forest

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626) ![License: MIT](https://img.shields.io/badge/License-MIT-green)

Projeto de classificação que prevê se um paciente com hepatite **sobrevive ou vai a óbito** a partir de 19 variáveis clínicas e laboratoriais, comparando **Árvore de Decisão** e **Random Forest** com scikit-learn.

> **EN:** Binary classification of hepatitis patient survival (UCI Hepatitis dataset) comparing a Decision Tree and a Random Forest, with hyperparameter tuning, repeated stratified cross-validation, ROC/AUC analysis and feature importance. Random Forest reached **AUC ≈ 0.88** vs **≈ 0.76** for the Decision Tree.

📓 **Notebook:** [`HepatiteForecasting.ipynb`](HepatiteForecasting.ipynb)

## O que foi feito

1. **Limpeza dos dados** — valores ausentes (`?`) removidos; 80 de 155 pacientes com registro completo (16% de óbitos → base desbalanceada).
2. **Análise exploratória** — distribuição da classe e comparação das variáveis laboratoriais entre os desfechos.
3. **Separação treino/teste** 90%/10% estratificada e reprodutível (`random_state`).
4. **Ajuste de hiperparâmetros** com `GridSearchCV` (10 folds estratificados, métrica AUC ROC).
5. **Avaliação** com validação cruzada repetida (10 folds × 5 repetições), matriz de confusão e curva ROC a partir das probabilidades previstas.
6. **Interpretação** — importância das variáveis e visualização da árvore.

## Resultados

Validação cruzada repetida (média ± desvio padrão):

| Modelo | Acurácia | Acurácia balanceada | AUC ROC |
|---|---|---|---|
| Árvore de Decisão | 0,860 ± 0,127 | 0,714 ± 0,252 | 0,764 ± 0,254 |
| **Random Forest** | **0,873 ± 0,092** | 0,713 ± 0,224 | **0,880 ± 0,139** |
| Random Forest (variáveis ao quadrado) | 0,865 ± 0,093 | 0,705 ± 0,220 | 0,878 ± 0,141 |

- A **Random Forest** ordena melhor os pacientes por risco (AUC maior e mais estável).
- O **tempo de protrombina (`PROTIME`)** é a variável mais importante; em seguida aparecem fosfatase alcalina, albumina e bilirrubina — marcadores de função hepática.
- No conjunto de teste (8 pacientes, 1 óbito) todos os modelos acertaram 100%, mas por ser tão pequeno a validação cruzada é a estimativa confiável.

| Importância das variáveis | Árvore de Decisão ajustada |
|---|---|
| ![Importância das variáveis](images/feature_importance.png) | ![Árvore de decisão](images/decision_tree.png) |

## Como executar

```bash
git clone https://github.com/marinacsqueiroz/DataAnalysisWithTree.git
cd DataAnalysisWithTree
pip install -r requirements.txt
jupyter notebook HepatiteForecasting.ipynb
```

## Estrutura

```
├── HepatiteForecasting.ipynb   # análise completa
├── data/                       # base Hepatitis (treino e teste)
├── images/                     # gráficos gerados pelo notebook
├── requirements.txt
└── LICENSE
```

## Dados

[Hepatitis — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/46/hepatitis) (licença CC BY 4.0), na versão dividida em treino/teste de [zahangirbd/medical_data_for_classification](https://github.com/zahangirbd/medical_data_for_classification/tree/master/data/Hepatitis).

## Licença

Código sob a licença [MIT](LICENSE). Os dados seguem a licença da fonte original (CC BY 4.0).

## Referências

- Pedregosa et al. *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, pp. 2825–2830, 2011.
