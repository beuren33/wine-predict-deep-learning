# 🇧🇷 Predição da Qualidade de Vinhos com Deep Learning e MLflow

## Visão Geral do Projeto

Este projeto tem como objetivo desenvolver, treinar e avaliar um modelo de **Deep Learning** para **previsão da qualidade de vinhos**, utilizando técnicas modernas de **Machine Learning Engineering e MLOps**. O foco principal está na construção de um pipeline reprodutível e rastreável , desde a preparação dos dados até a comparação de modelos.

O problema abordado é de **regressão**, onde o modelo aprende padrões a partir de características físico-químicas do vinho para estimar sua qualidade.

---

## Objetivo

* Prever a **qualidade do vinho** a partir de variáveis numéricas
* Avaliar diferentes arquiteturas de redes neurais
* Aplicar boas práticas de experimentação e rastreamento com **MLflow**
* Comparar modelos de forma objetiva utilizando métricas de erro

---

## Pipeline do Projeto

O fluxo seguido neste projeto foi:

1. Separação dos dados em **treino, validação e teste**
2. Normalização dos dados com base no conjunto de treino
3. Construção do modelo com **Keras (TensorFlow)**
4. Treinamento com otimizador **SGD (Stochastic Gradient Descent)**
5. Avaliação utilizando **RMSE (Root Mean Squared Error)**
6. Rastreamento de parâmetros, métricas e modelos com **MLflow**
7. Otimização de hiperparâmetros com **Hyperopt**

---

## Evolução do Modelo

Durante o desenvolvimento, diferentes arquiteturas foram testadas de forma incremental:

### Modelo Inicial

* Arquitetura simples
* Uma única camada densa com **64 neurônios**
* Objetivo: estabelecer um baseline

### Modelo Intermediário

* Arquitetura ampliada
* Duas camadas densas: **128 → 64 neurônios**
* Resultado: melhora consistente no erro de validação

Essa evolução mostrou que o aumento controlado da capacidade do modelo permitiu capturar melhor as relações não lineares presentes nos dados, sem causar overfitting significativo.

---

## Otimizador e Hiperparâmetros

O modelo final utilizou o otimizador **SGD**, com ajuste fino dos seguintes hiperparâmetros:

* **Learning Rate (lr)**
* **Momentum**

A busca pelos melhores valores foi feita de forma sistemática utilizando **Hyperopt**, sempre avaliando o desempenho no conjunto de validação.

### Melhores parâmetros encontrados:

* Learning Rate ≈ 0.043
* Momentum ≈ 0.43

---

## Métrica de Avaliação

A métrica escolhida para avaliação e comparação dos modelos foi o **RMSE (Root Mean Squared Error)**.

### Por que RMSE?

* Penaliza erros maiores de forma mais severa
* Mantém a mesma unidade da variável alvo
* É amplamente utilizada em problemas de regressão

### Resultado

O melhor modelo alcançou aproximadamente:

**RMSE ≈ 0.717** (validação)

Este foi o menor erro obtido entre as arquiteturas e configurações testadas, tornando este modelo o candidato final.

---

## Rastreamento com MLflow

Todas as execuções do modelo foram rastreadas com **MLflow**, incluindo:

* Parâmetros de treino
* Métricas de avaliação
* Arquitetura do modelo
* Artefatos do modelo final

Isso permitiu:

* Comparação objetiva entre diferentes runs
* Reprodutibilidade dos experimentos
* Escolha clara do melhor modelo com base em métricas

---

## Conclusão

Este projeto demonstra um pipeline completo de **Deep Learning aplicado a dados tabulares**, com foco em boas práticas de experimentação e avaliação. A escolha final do modelo foi baseada exclusivamente em métricas de validação, garantindo rigor técnico e evitando vieses.

O resultado obtido mostra que arquiteturas moderadamente profundas, combinadas com otimização adequada de hiperparâmetros, podem gerar ganhos reais de desempenho.

---

# 🇺🇸 Wine Quality Prediction with Deep Learning and MLflow

## Project Overview

This project aims to develop, train, and evaluate a **Deep Learning** model to **predict wine quality**, applying modern **Machine Learning Engineering and MLOps** practices. The main focus is on building a reproducible, traceable, and well-documented pipeline, from data preparation to model comparison.

The task is a **regression problem**, where the model learns patterns from physicochemical features to estimate wine quality.

---

## Objective

* Predict wine quality from numerical features
* Evaluate different neural network architectures
* Apply best practices for experimentation using **MLflow**
* Objectively compare models using error metrics

---

## Project Pipeline

The workflow followed in this project:

1. Split data into **training, validation, and test sets**
2. Normalize features based on training data
3. Build models using **Keras (TensorFlow)**
4. Train using **SGD (Stochastic Gradient Descent)** optimizer
5. Evaluate performance with **RMSE (Root Mean Squared Error)**
6. Track experiments, metrics, and models with **MLflow**
7. Tune hyperparameters using **Hyperopt**

---

## Model Evolution

Different architectures were tested incrementally:

### Initial Model

* Simple architecture
* Single dense layer with **64 neurons**
* Goal: establish a baseline

### Improved Model

* Expanded architecture
* Two dense layers: **128 → 64 neurons**
* Result: consistent improvement in validation error

This evolution demonstrated that a controlled increase in model capacity allowed better learning of non-linear relationships without significant overfitting.

---

## Optimizer and Hyperparameters

The final model used the **SGD optimizer**, with fine-tuning of:

* **Learning Rate (lr)**
* **Momentum**

Hyperparameter optimization was performed systematically using **Hyperopt**, always evaluating on the validation set.

### Best parameters found:

* Learning Rate ≈ 0.043
* Momentum ≈ 0.43

---

## Evaluation Metric

The chosen evaluation metric was **RMSE (Root Mean Squared Error)**.

### Why RMSE?

* Penalizes large errors more strongly
* Maintains the same unit as the target variable
* Widely used for regression problems

### Result

The best model achieved approximately:

**RMSE ≈ 0.717** (validation)

This was the lowest error among all tested architectures and configurations, making it the final candidate model.

---

## MLflow Tracking

All experiments were tracked using **MLflow**, including:

* Training parameters
* Evaluation metrics
* Model artifacts
* Architecture configurations

This enabled:

* Objective comparison across runs
* Experiment reproducibility
* Clear selection of the best-performing model

---

## Conclusion

This project presents a complete **Deep Learning pipeline for tabular data**, emphasizing solid experimentation and evaluation practices. The final model selection was based solely on validation metrics, ensuring technical rigor and avoiding data leakage.

The results show that moderately deep architectures, combined with proper hyperparameter tuning, can yield meaningful performance improvements.

---

## Next Steps

* Test alternative optimizers (Adam, RMSprop)
* Apply regularization techniques (Dropout, L2)
* Add Early Stopping
* Evaluate final performance on the test set
